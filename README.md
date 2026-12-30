# 🏫 School Monitoring Bot (Telegram SaaS)

Maktab o'qituvchilari va adminlari uchun professional Telegram bot.

## ⚙️ O'rnatish

```bash
# 1. Reponi klonlash
git clone https://github.com/NURIDDIN28/telegram_bot.git
cd telegram_bot

# 2. Kutubxonalarni o'rnatish
pip install -r requirements.txt

# 3. .env faylini yaratish
# .env.example dan nusxa oling va to'ldiring
cp .env.example .env

# 4. Botni ishga tushirish (lokal sinov uchun)
python main.py
```

## 🖥 Linux VPS’da 24/7 ishlatish

Botning doimiy ishlashi uchun uni SSH sessiyasida qo‘lda ishga tushirmang. `systemd`
xizmati server qayta yuklanganda botni avtomatik boshlaydi va jarayon to‘xtab qolsa
qayta ishga tushiradi.

1. Loyihani serverda `/opt/schools-main` manziliga joylang, virtual muhit yarating
   va kutubxonalarni o‘rnating:

   ```bash
   sudo python3 -m venv /opt/schools-main/.venv
   sudo /opt/schools-main/.venv/bin/pip install -r /opt/schools-main/requirements.txt
   ```

2. `.env` faylini `/opt/schools-main/.env` ga joylang va `BOT_TOKEN`, `OWNER_ID`
   qiymatlarini kiriting. Xizmatdagi `User=bot` ishlashi uchun bot foydalanuvchisini
   (agar hali mavjud bo‘lmasa) yarating va loyiha fayllarini unga bering:

   ```bash
   sudo useradd --system --home-dir /opt/schools-main --no-create-home --shell /usr/sbin/nologin bot
   sudo chown -R bot:bot /opt/schools-main
   sudo chmod 600 /opt/schools-main/.env
   ```

   `bot` foydalanuvchisi avvaldan mavjud bo‘lsa, `useradd` buyrug‘ini o‘tkazib
   yuboring. Boshqa Linux foydalanuvchisidan foydalansangiz,
   `deploy/school-monitor-bot.service` ichidagi `User=bot` qiymatini o‘zgartiring.

3. Xizmatni o‘rnating va yoqing:

   ```bash
   sudo cp /opt/schools-main/deploy/school-monitor-bot.service /etc/systemd/system/
   sudo systemctl daemon-reload
   sudo systemctl enable --now school-monitor-bot
   sudo systemctl status school-monitor-bot
   ```

   Jurnallar: `sudo journalctl -u school-monitor-bot -f`

`systemd` faqat Linux VPS/VM’ning o‘zida ishlaydi. Hosting provayderi VM’ni
to‘xtatsa yoki ilovani scale-to-zero qilsa, platformada doimiy ishlaydigan
instance/tarifni tanlang; Python ichidagi heartbeat buni chetlab o‘ta olmaydi.

## 🔑 .env sozlamalari

| O'zgaruvchi | Tavsifi |
|---|---|
| `BOT_TOKEN` | BotFather dan olingan token |
| `OWNER_ID` | Bot egasining Telegram ID raqami |

## 📋 Funksiyalar

- ✅ O'qituvchilarni tasdiqlash tizimi
- 📅 Dars jadvali boshqaruvi (CRUD)
- 📊 Baho nazorati va eslatmalar
- 📂 Excel import/export
- 📢 Ommaviy xabarnoma (Broadcast)
- 📈 Vizual statistika (Matplotlib)
- 🔒 Majburiy kanal obunasi
- 💓 Xatolikdan keyin qayta ishga tushish; Linux VPS’da `systemd` bilan 24/7 xizmat

## 🛠 Texnologiyalar

- Python 3.11+
- aiogram 3.x
- SQLite3
- APScheduler
- Pandas & Openpyxl
- Matplotlib

## 👨‍💻 Muallif

**Malikov Nuriddin**
