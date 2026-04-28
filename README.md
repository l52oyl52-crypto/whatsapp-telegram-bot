# 🤖 WhatsApp Telegram Bot

بوت Telegram يفحص حالة أرقام WhatsApp ويراقب التغييرات والحظر

## ✨ الميزات

✅ فحص حالة الأرقام (نشط/محظور)
✅ إشعارات فورية عند التغييرات
✅ حفظ السجلات في قاعدة بيانات
✅ مراقبة دورية للأرقام
✅ واجهة سهلة عبر Telegram

## 📋 المتطلبات

- Node.js 14+
- MongoDB
- رقم WhatsApp نشط

## 🚀 التثبيت

### 1️⃣ استنساخ المشروع
```bash
git clone https://github.com/l52oyl52-crypto/whatsapp-telegram-bot.git
cd whatsapp-telegram-bot
```

### 2️⃣ تثبيت المكتبات
```bash
npm install
```

### 3️⃣ إعداد ملف .env
أنشئ ملف `.env` وأضف:
```
TELEGRAM_TOKEN=your_token_here
ADMIN_ID=your_telegram_id
MONGODB_URI=mongodb://localhost:27017/whatsapp-checker
CHECK_INTERVAL=3600000
```

### 4️⃣ تشغيل البوت
```bash
npm start
```

### 5️⃣ مسح الباركود
عند التشغيل، امسح QR code بـ WhatsApp

## 📚 الأوامر

| الأمر | الوصف |
|------|-------|
| `/check <رقم>` | فحص رقم WhatsApp |
| `/add <رقم>` | إضافة رقم للمراقبة |
| `/list` | عرض الأرقام المراقبة |
| `/status` | حالة الاتصال |
| `/remove <رقم>` | حذف رقم من المراقبة |

## ⚠️ ملاحظات مهمة

- 🔒 لا تشارك التوكن مع أحد
- 🚫 لا تضع .env في Git
- ⏱️ قد يتطلب انتظار بين الفحوصات