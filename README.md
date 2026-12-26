# Огонь и Вода — in GrapeLang (`GL-26`)

[![Language: GrapeLang](https://img.shields.io/badge/Language-GrapeLang-722F37?style=for-the-badge&logoColor=white)](https://github.com/GrapeS-T/GrapeLang)
[![Platform: Android & Windows](https://img.shields.io/badge/Platform-Android%20%7C%20Windows-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/NeoKirilX/fire-and-water-grape/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

8-битный платформер **«Огонь и Вода»** на **GrapeLang (`GL-26`, `.manda`)** для Android и Windows.

## Что внутри
- **10 уровней**:
  1. Лесной храм · 2. Мост стихий · 3. Забытый грот · 4. Кузница лавы · 5. Кислотный лабиринт
  6. Зеркало воды · 7. Сердце храма · 8. Подвижные плиты · 9. Кристальный лифт · 10. Испытание стихий
- Лава (опасна для Воды), вода (опасна для Огня), кислота (опасна для обоих), замедление в своей стихии.
- Подвижные платформы и лифты, one-way ступени и выдвижные мосты, ящики, кнопки, рычаги, ворота, кристаллы и двери.
- Анимации персонажей, факелов, луж, кристаллов и частиц.
- Музыка и 8-бит звуки (ходьба, прыжок, приземление, брызги, подбор кристаллов, кнопки, рычаги, смерть, победа, наведение и клики в меню).
- Интерактивное меню с табличкой `in GrapeLang` на верёвках.

## Управление
- **Android**: мультитач-кнопки или клавиатура (`A/D/W` — Огонь, `←/→/↑` — Вода, `R` — рестарт, `P`/`Esc` — пауза).
- **Windows**: `A/D/W` — Огонь, `←/→/↑` — Вода, `R` — рестарт, `1–9` / `0` — выбор уровня, `M` — музыка вкл/выкл, `Enter`/`Space` или мышь — кнопки, `Esc` — меню/выход.

## Сборка

### Android (`manda 16dfb0+`)
```powershell
manda fmt --check src\*.manda
manda check
manda test --fail-on-skip
manda apk --release
manda verify fire-and-water.apk
```
Универсальный **`fire-and-water.apk`** работает на Android 9+ (`arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86`).

### Windows (`grape-native`)
```powershell
grape-win-x64.exe build win\fire_and_water_win.manda -o fire-and-water-win-x64.exe --arch x64 --gui
grape-win-x64.exe build win\fire_and_water_win.manda -o fire-and-water-win-x86.exe --arch x86 --gui
```

## Лицензия
[**MIT**](LICENSE) (`Copyright (c) 2026 NeoKirilX`).
