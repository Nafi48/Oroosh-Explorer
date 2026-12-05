# OROSH Explorer: Every balcony, a nature lab

> **Aethermind 2026 · Category: Edtech · Primary SDG Target 4.7**
> Team: Gatiz · Members: Shad, Nafi, Naima, Mursaleen

OROSH is a balcony birdhouse kit that opens an AI-powered nature-learning app. A child scans the QR code on the birdhouse, and the **OROSH Explorer** web app opens in the browser with no download. From there the child can:

- 📷 **Identify** birds, insects and plants with the phone camera, with names in Bangla and English
- 📓 Collect species in a **Nature Journal** ("Dhaka Balcony Collection", 50 species)
- 🧪 Complete weekly **science missions** with XP, badges and quizzes
- 🩺 Diagnose sick plants with the **AI Plant Doctor** and get bird-safe organic fixes
- 🧑‍🏫 Let teachers track the class on a **dashboard**, while parents receive a **weekly learning report**

## Round 1 status (as of 5 Dec 2026)

This repository currently contains **only a static frontend mockup and documentation**, as required by Rulebook §3.2 and §5.3. It contains **no backend, database, API or AI code**. All functional code will be written and committed during the official build window, **11 Dec 2026 12:00 PM to 20 Dec 2026 11:59 PM**.

| Item | Link |
|---|---|
| Code repository | https://github.com/Nafi48/Oroosh-Explorer |
| Live mockup | https://nafi48.github.io/Oroosh-Explorer/ |
| Pitch deck (PDF) | [paste Google Drive link] |
| Budget & financial model | https://docs.google.com/spreadsheets/d/1S6PdQSTacMfUH1webSJ1VcW1dZ8BtyGINQ3JGRXR2K8/edit?usp=sharing |
| Video pitch | [paste YouTube link] |

### Mockup screens
`index.html` is a single static page with 9 clickable screens: QR landing → Home → Identify → Species result + quiz → Journal → Missions → Plant Doctor → Teacher dashboard → Parent report. All data is hard-coded sample data. You can jump to a screen with a URL hash, e.g. `index.html#teacher`.

## Planned architecture (to be built 11–20 Dec)

```
Phone browser (PWA, Next.js)
   │  photo / audio / mission events
   ▼
FastAPI backend ── Mission engine (adaptive, per child)
   │                 └─ LLM used only to phrase explanations, grounded in our species DB
   ├── Vision model (fine-tuned, Bangladesh species) ── ONNX Runtime
   ├── Sound ID (BirdNET, filtered to Dhaka species + season)
   ├── Plant Doctor (leaf-disease classifier)
   ▼
PostgreSQL + PostGIS (journals, schools, biodiversity map)
```

## Run the mockup locally
Open `index.html` in a browser. No build step is needed.

## Deploy
- **Netlify:** drag this folder onto https://app.netlify.com/drop
- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root

## AI and third-party tool disclosure (Rulebook §7.2)
- **AI-assisted work:** Claude (Anthropic) was used to help write the static mockup code, this README, the pitch deck text and the video script. The team reviewed and edited all of it.
- **AI-generated images:** the product images in `assets/` (`birdhouse.jpg`, `balcony.jpg`, `kit.jpg`) are AI-generated concept renders and are labelled as such in the mockup and the deck.
- **Fonts:** Outfit and Hind Siliguri via Google Fonts (SIL Open Font License).
- **Planned open-source / data (build phase):** BirdNET, ONNX Runtime, iNaturalist open-licensed research-grade observations, PlantVillage dataset. Exact licences will be listed here when they are added.

## License
[MIT](LICENSE) © 2026 Gatiz
