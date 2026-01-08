# Telegram Camera (Vercel) + WhatsApp Redirect

## What it does
- User clicks "تشغيل الكاميرا" -> browser asks permission.
- User clicks "التقاط وإرسال للتلغرام" -> takes a photo and sends it to Telegram via a Vercel API route.
- After successful send, redirects to WhatsApp: https://wa.me/905317796427

## Deploy on Vercel
1) Create a new Vercel project from this folder.
2) In Vercel Project Settings -> Environment Variables, add:
   - BOT_TOKEN = (from BotFather)
   - CHAT_ID   = (your chat id or group id)
   Choose: Production + Preview + Development
3) Redeploy.

## Test API
Open:
  https://YOUR_DOMAIN.vercel.app/api/upload
Should show Method not allowed (GET).
