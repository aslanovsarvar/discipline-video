# Видео «What if you stopped procrastinating» (Remotion, 16:9, ~4:45)

Проект собран по скиллу doodle-shorts-remotion. Озвучка уже лежит в `public/voice.mp3`,
шоты написаны в `src/Video.tsx` и привязаны к абзацам озвучки, субтитры берутся из `script/voice.txt`.
Из-за ограничений сети в моей среде я не смог установить Remotion, поэтому проект НЕ запускался и кадры не проверялись.

## Запуск на своём компьютере
Нужны Node.js 18+ (nodejs.org, кнопка LTS) и ffmpeg (Windows: `winget install Gyan.FFmpeg`; Mac: `brew install ffmpeg`).
Открой терминал в этой папке и выполни по порядку:

1. `npm install`                                          (1–3 минуты)
2. `node tools/whisper.mjs public/voice.mp3 en`           (тайминги слов; в первый раз качает модель ~470 МБ)
3. `node tools/plan.mjs`                                  (субтитры и тайминги шотов по абзацам)
4. `node tools/music.mjs 290 calm`                        (фоновая музыка без лицензий → public/music.wav)
5. Проверка кадра: `npx remotion still src/index.ts Video checks/s1.png --frame=300`  (кадр = секунда × 30)
6. Превью (половинный размер): `npx remotion render src/index.ts Video out/preview.mp4 --scale=0.5 --concurrency=4`
7. Финал 1920×1080: `npx remotion render src/index.ts Video out/final.mp4 --concurrency=4`

Если рендер падает на WebGL: в `remotion.config.ts` замени `"angle"` на `"swiftshader"` (медленнее, но работает везде).
Шоты по абзацам: 0 хук, 1 «we've all been there», 2 «imagine», 3 причины, 4 скролл, 5 ловушка «tomorrow», 6 цикл,
7 день 1, 8 неделя, 9 месяц, 10 доверие, 11 год, 12 тишина в голове, 13–16 правила, 17 трюк, 18 вызов, 19–20 финал.
