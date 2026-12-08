# Lab-06 · Компонентний інтерфейс PetPulse та usability-тестування

Практична робота №6 з дисципліни «UI/UX дизайн» (теми 7 і 8) · Велигодська А. С., група 621п · ХАІ, 2026

Робота продовжує №5: Hi-Fi прототип PetPulse v1.4.0 (Material Design 3) розкладено на бібліотеку компонентів, а сам прототип перевірено на користувачах.

## Структура

```
Lab-06/
├── prototype/
│   └── index.html            ← Hi-Fi прототип v1.4.0 з роботи №5 (об’єкт тестування)
├── components/
│   └── index.html            ← бібліотека компонентів (Master Components, Variants, Properties,
│                                Auto Layout, Figma Issues, i18n/RTL)
├── usability/
│   ├── test-plan.md          ← план тестування, завдання, сценарій модератора
│   ├── moderator.html        ← панель модератора: секундомер, протокол, SEQ, SUS, експорт CSV
│   └── usability_metrics.xlsx← розрахунок CR, Time on Task, SUS, 95 % ДІ, SUM (формули)
├── screenshots/              ← знімки для звіту
└── video/                    ← фрагменти відеопротоколів (просунутий рівень)
```

## Як відкрити

- Бібліотека компонентів: `https://anna-00123.github.io/Pet-Pulse-6/Lab-06/components/`
- Панель модератора: `https://anna-00123.github.io/Pet-Pulse-6/Lab-06/usability/moderator.html`
- Прототип, який тестується (з роботи №5): `https://anna-00123.github.io/Pet-Pulse-6/Lab-06/prototype/`

Усі сторінки працюють локально без встановлення: досить відкрити `index.html` у браузері.

## Компоненти

| Component set | Variant-властивості | Інші властивості | Варіантів |
|---|---|---|---|
| Button | Style (Filled/Tonal/Outlined/Text) × State (Default/Hover/Focused/Pressed/Disabled) | Label (Text), Show icon (Boolean), Icon (Instance swap) | 20 |
| Chip | Type (Filter/Assist/Time slot) × State (Default/Selected/Disabled/Error) | Label, Leading icon | 12 |
| TextField | State (Empty/Focused/Filled/Error/Disabled) | Label, Value, Supporting text, Support | 5 |
| MedRow | Status (Pending/Issued/Overdue) × Selected (Boolean) | Name, Dose, Period, Time | 6 |
| StatusCard | Tone (Primary/Secondary/Tertiary/Error) | Title, Value, Icon | 4 |
| NavItem | State (Default/Hover/Active) | Label, Badge, Count, Icon | 3 |
