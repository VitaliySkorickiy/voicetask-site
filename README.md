# Сайт «Голосовые заметки Offline»

Статический сайт приложения VoiceTask (ru.vitaliyskorickiy.voicetask) для RuStore. Публикуется через GitHub Pages из ветки main, папка / (root).

Адрес: https://vitaliyskorickiy.github.io/voicetask-site/

- index.html — главная: описание, возможности, скачать, купить Pro (форма Robokassa в блоке #robokassa-payment), как получить ключ, документы, контакты
- privacy.html — политика конфиденциальности (ссылка для RuStore)
- offer.html — публичная оферта: Pro 199 ₽ один раз, оплата на сайте через Robokassa или СБП в боте, ключ на e-mail и/или в Telegram-боте
- refund.html, consent.html, disclaimer.html — остальные документы

## Кнопка «Скачать APK»

Сейчас ведёт в RuStore. После выхода APK:
1. Releases → Draft a new release → тег v1.6.0 → прикрепить файл, переименованный в `voicetask.apk` → Publish release.
2. В `index.html` в строке с `id="apk"` заменить href на
   https://github.com/VitaliySkorickiy/voicetask-site/releases/latest/download/voicetask.apk
Дальше при каждом новом релизе достаточно прикрепить новый `voicetask.apk` — ссылка не меняется.

Скриншоты в `screens/` — настоящие, со страницы RuStore (версия 1.5.2). Карточки в `slides/` — рекламные макеты, не скриншоты.

Исходники приложения сюда не кладите — только сайт.
