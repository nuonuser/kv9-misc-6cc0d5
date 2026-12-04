# Linkyar

ربات تلگرام خصوصی ساخت لینک دانلود.

## حالت اجرا

روزی ۱۰ صبح تا ۱۰ شب (به وقت تهران) با long-polling فوری روی GitHub Actions.

دو اجرای cron: 06:30 و 12:30 UTC. RESPAWN_PAT لازم نیست.

## Secrets

- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_API_ID`
- `TELEGRAM_API_HASH`

مدیر: `ADMIN_USER_IDS`
