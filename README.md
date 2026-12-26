# 1-1-va-1-N-munosabatlarni-tashqi-kalitlar-bilan-modellashtirish
Quyida **1:N** (`mualliflar` ↔ `kitoblar`) va **1:1** (`users` ↔ `user_profiles`) munosabatlarni `FOREIGN KEY`, `UNIQUE` va `ON DELETE` qarorlari bilan modellashtiruvchi SQL sxema keltirilgan.

---

### 1. 1:N munosabat: `mualliflar` va `kitoblar`

Bitta muallif ko'p kitob yozishi mumkinligi sababli `muallif_id` tashqi kaliti **"ko'p" tomonga (`kitoblar`)** qo'yiladi va unga `UNIQUE` qo'yilmaydi — aks holda har bir muallif faqat bitta kitob yozishga cheklanib qolardi.

```sql
-- 1:N MUNOSABAT: mualliflar (1) -> kitoblar (N)
--
-- NEGA FK "BIR" TOMONDA (mualliflar) TURA OLMAYDI?
--   Agar mualliflar jadvalida kitob_id ustuni bo'lsa, bir muallifning bir nechta
--   kitobini saqlash uchun o'sha ustunga bir nechta qiymat (masalan, "1, 5, 9")
--   yoki takroriy muallif qatorlari yozishga to'g'ri keladi. Bu Birinchi Normal
--   Shakl (1NF) ni buzadi (ustunda atomar bo'lmagan qiymatlar yoki takrorlanish
--   paydo bo'ladi). Shuning uchun FK "ko'p" tomonga — kitoblar jadvaliga qo'yiladi.

CREATE TABLE mualliflar (
    id   INT PRIMARY KEY,
    ism  VARCHAR(120) NOT NULL
);

CREATE TABLE kitoblar (
    id           INT PRIMARY KEY,
    sarlavha     VARCHAR(200) NOT NULL,
    muallif_id   INT NOT NULL,
    -- UNIQUE yo'q: bitta muallif bir nechta kitobga ega bo'lishi mumkin.
    -- ON DELETE RESTRICT: muallifga bog'langan kitoblar bor ekan, muallifni
    -- tasodifan o'chirib yuborishni taqiqlaydi (katalog yaxlitligini saqlaydi).
    FOREIGN KEY (muallif_id) REFERENCES mualliflar(id) ON DELETE RESTRICT
);

```

---

### 2. 1:1 munosabat: `users` va `user_profiles`

Foydalanuvchi profili ixtiyoriy bo'lgani va og'ir/maxfiy ma'lumotlarni saqlagani uchun `user_profiles` alohida jadval qilingan. `user_id` ustuni `user_profiles` jadvalida ham `PRIMARY KEY` (1:1 ni ta'minlaydi), ham `users(id)` ga `FOREIGN KEY` sifatida belgilangan.

```sql
-- 1:1 MUNOSABAT (ixtiyoriy profil): users (0..1) <-> user_profiles (0..1)
--
-- NEGA user_profiles ALOHIDA JADVAL (users ichidagi ustunlar emas)?
--   1. Ixtiyoriy ma'lumot / NULL lar: ko'p foydalanuvchida profil bo'lmasligi
--      mumkin; users jadvaliga qo'shilsa, bo'sh (NULL) ustunlar ko'payadi.
--   2. Og'ir / maxfiy ustunlar: biografiya/matn/sozlamalar kabi katta yoki
--      maxfiy ustunlarni ajratish asosiy autentifikatsiya/foydalanuvchi so'rovlarini
--      tezlashtiradi va ruxsatlarni (access control) aniqroq ajratish imkonini beradi.

CREATE TABLE users (
    id        INT PRIMARY KEY,
    username  VARCHAR(80) NOT NULL UNIQUE,
    email     VARCHAR(120) NOT NULL UNIQUE
);

CREATE TABLE user_profiles (
    user_id     INT PRIMARY KEY, -- PK = 1:1 kafolati (bir user_id faqat bitta profilga ega)
    bio         TEXT,
    maxfiy_qayd VARCHAR(255),
    -- ON DELETE CASCADE: foydalanuvchi o'chirilsa, unga tegishli profil ham
    -- avtomatik o'chiriladi (yetim qolgan profil ma'lumotlari saqlanmaydi).
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

```

---

### 3. Namunaviy `INSERT` lar: profilsiz user va 1:1 cheklovi

Quyidagi misollarda:

* `user_id = 2` (Vali) profilsiz foydalanuvchi sifatida qoladi;
* `user_id = 1` (Aziza) bitta profilga ega bo'ladi;
* `user_id = 1` uchun ikkinchi profil qo'shishga urinish `PRIMARY KEY` (1:1) cheklovi sababli rad etiladi.

```sql
-- Mualliflar va 1:N kitoblar
INSERT INTO mualliflar (id, ism) VALUES
(1, 'Abdulla Qodiriy');

INSERT INTO kitoblar (id, sarlavha, muallif_id) VALUES
(10, 'O''tkan kunlar', 1),
(11, 'Mehrobdan chayon', 1); -- Bir xil muallif_id (1) — 1:N ruxsat beradi

-- Foydalanuvchilar
INSERT INTO users (id, username, email) VALUES
(1, 'aziza', 'aziza@example.com'),
(2, 'vali', 'vali@example.com');

-- user_id = 1 uchun profil (ishlaydi); user_id = 2 profilsiz qoladi (ishlaydi)
INSERT INTO user_profiles (user_id, bio, maxfiy_qayd) VALUES
(1, 'Kitobxon va dasturchi', 'Maxfiy eslatma #1');

-- QUYIDAGI INSERT XATO BERADI (PRIMARY KEY / UNIQUE buzilishi):
-- user_id = 1 allaqachon profilga ega, ikkinchi profilga ruxsat yo'q.
INSERT INTO user_profiles (user_id, bio, maxfiy_qayd) VALUES
(1, 'Ikkinchi profil urinishi', 'Xato bo''lishi kerak');

```
1:1 va 1:N munosabatlarni tashqi kalitlar bilan modellashtirish bo'yicha 4 savollik test tayyorlandi. Unda tashqi kalit joylashuvi, UNIQUE cheklovi va ON DELETE amallari sinovdan o'tkaziladi. Qiyinlik darajasi yoki mavzu yo'nalishini istalgan vaqt o'zgartirishingiz mumkin.
https://share.gemini.google/dejBo1E2Yzbm
