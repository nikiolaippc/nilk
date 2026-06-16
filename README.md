# ЯДРО — Прокачай себя

A self-contained, mobile-first gamified self-improvement web app (RPG-style life
tracker). The interface is in Russian; "ЯДРО" means "Core".

The whole app is a single static `index.html` (HTML + CSS + vanilla JS, no build
step and no dependencies) plus image assets.

## Running

Just open `index.html` in a browser, or serve the folder over HTTP:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

The layout is designed for a phone-sized viewport (max width 440px).

## Screens

A bottom navigation bar switches between five screens:

- **Главная** (Home) — daily mission, contour strip, next steps
- **Квесты** (Quests) — featured quest and quest list
- **Контуры** (Contours) — the eight life areas and their levels
- **Аналитика** (Analytics) — progress / resonance overview
- **Профиль** (Profile) — avatar, rank, and an orbit of contour spheres

## Concepts

- **Контуры / Contours** — eight life areas, each with its own color, level and
  XP: Тело (Body), Разум (Mind), Проекты (Projects), Соц. связи (Social),
  Деньги (Money), Энергия (Energy), Дисциплина (Discipline), Креатив
  (Creativity).
- **Ранги / Ranks** — F, E, D, C, B, A, S.
- **Валюта / Currencies** — charge, dust, shard.

User settings (display name, visual FX, starfield) are persisted in
`localStorage`.

## Structure

```
index.html            # entire app: markup, styles and logic
assets/
  avatar.jpg          # profile portrait
  contours/           # icons for the eight life areas (+ body_featured)
  core/               # rank badges F..S
  currency/           # charge / dust / shard icons
  nav/                # bottom-nav icons (on/off states)
```
