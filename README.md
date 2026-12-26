# Огонь и Вода (8-bit) — in GrapeLang (`GL-26`)

[![Language: GrapeLang](https://img.shields.io/badge/Language-GrapeLang-722F37?style=for-the-badge&logoColor=white)](https://github.com/GrapeS-T/GrapeLang)
[![Platform: Android](https://img.shields.io/badge/Platform-Android%209%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/NeoKirilX/fire-and-water-grape/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

8-битный платформер **«Огонь и Вода»**, написанный **100% на GrapeLang (`GL-26`, `.manda`)** — **10 уровней**, **0 картинок**, **0 внешних шейдеров**, подвижные платформы («передвигающиеся дорожки»), лава, вода, кислота, процедурные анимации персонажей и оригинальные 8-бит чиптюн SFX.

## Особенности
- **100% pure GrapeLang (`src/*.manda`, 8 файлов)** — **0** Java/Kotlin/C++/XML/PNG/GLSL-файлов на диске.
- **0 картинок**: весь 8-бит визуал рисуется процедурно (встроенный GLSL solid-color шейдер в `GLGameView.manda` + `SpriteAnim.manda`).
- **10 уровней** (проверены физическим авто-тестом прыжков):
  1. Лесной храм · 2. Мост стихий · 3. Забытый грот · 4. Кузница лавы · 5. Кислотный лабиринт
  6. Зеркало воды · 7. Сердце храма · 8. Подвижные плиты · 9. Кристальный лифт · 10. Испытание стихий
- **Механики**: лава (опасна для Воды), вода (опасна для Огня), кислота (опасна для обоих), **подвижные платформы/лифты (`MovingPlatform`)** с направляющими и шевронами, ящики, кнопки, рычаги, ворота/мосты, факелы, кристаллы и двери.
- **Анимации персонажей**: idle-дыхание и моргание, 4-кадровый бег, прыжок/падение, живой огонь/хвостик воды, радостный прыжок у двери, 8-бит квадратные частицы и тряска экрана.
- **8-бит чиптюн звуки** (`assets/sfx/*.wav` через Android `SoundPool`): оригинальные процедурные PCM-семплы (`jump`, `gem_fire`, `gem_water`, `button`, `lever`, `death`, `level_clear`, `victory`).
- **Интерактивное меню**: табличка **`in GrapeLang`** на двух верёвках разной длины с физикой — можно тянуть пальцем.
- **Управление**: мультитач-кнопки для обоих игроков или клавиатура (`A/D/W` — Огонь, `←/→/↑` — Вода, `R` — рестарт, `P`/`Esc` — пауза).

## Сборка и тесты (требуется `manda 16dfb0+`)
```powershell
manda fmt --check src\*.manda
manda check
manda test --fail-on-skip
manda apk --release
manda verify fire-and-water.apk
```
Универсальный **`fire-and-water.apk`** (чистый Dalvik DEX, без нативных `.so`) работает на **ARM64 (`arm64-v8a`), ARM32 (`armeabi-v7a`), x86-64 и x86** Android 9+ (`minSdk 28`, `targetSdk 34`, подпись ECDSA P-256 v2+v3+v4).

## Windows сборка (`win/fire_and_water_win.manda`)
```powershell
grape-win-x64.exe build win\fire_and_water_win.manda -o fire-and-water-win-x64.exe --arch x64 --gui
grape-win-x64.exe build win\fire_and_water_win.manda -o fire-and-water-win-x86.exe --arch x86 --gui
```
Управление на Windows: **`A/D/W`** — Огонь, **`←/→/↑`** — Вода, **`R`** — рестарт, **`1–9` / `0`** — выбор уровня, **`M`** — музыка вкл/выкл, **`Enter`/`Space`** или мышь — кнопки, **`Esc`** — меню/выход.

## Лицензия
Проект распространяется под лицензией [**MIT**](LICENSE) (`Copyright (c) 2026 NeoKirilX`).
