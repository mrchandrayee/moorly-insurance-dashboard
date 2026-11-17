# Moorly — Insurance Application Workspace

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/moorly-insurance-dashboard/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

Runnable, standalone frontend reconstruction based on the uploaded 6.07-second, 720 × 1280, 30 fps screen recording.

## Run
1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. No npm install, bundler or build step is required.

Optional local server:
```bash
python3 -m http.server 8000
```
Open `http://localhost:8000`.

## Screens observed in the recording

### Desk / Overview
The product navigation reads Moorly, with Desk, Applications (14), Renewals, Bookroll, Policies, Agency bills and More. The top bar includes search, New, notifications and user initials NL. The greeting is “Good morning, Noa”.

Four metric cards:
- Open applications — 24; 14 applications moving.
- On offer now — $358,010; 5 quotes out.
- Bound this year — $1.75M; 34 policies.
- Commission, October — $34,362; +16% vs September.

Two main panels:
- “Premium on the water” — policies starting each month, last 12 months; Premium / Commission / Policies tabs.
- “Waiting on you” — tasks including Pell Harbor Ferry Co. follow-ups and offers.

### Applications / Pipeline
The pipeline header reads “24 applications moving · $1,482,900 indicated premium”. Visible stage columns:
1. Intake
2. Clearance
3. Risk review
4. Pre-bind
5. Offer
6. Bound · 60 days

The toolbar contains “Find an insured or an application number”, filters Hull, Cargo, Marina, Builder, Fishing, Charter and an “Only mine” toggle. Cards show business names, type, premium, insured value and age/due labels. Some visible names include Quill Dove Charters, Caraway Lobster Pound, Cutwater Fisheries Co-op, Gullwing Yacht Club, Pell Harbor Ferry Co. and Bluefin Row Marina.

### Application detail
The video opens Pell Harbor Ferry Co. — Hull & Machinery Program (v3), app ID HML-016-995-7731, status Open.

Progress stages:
- Intake — Sep 15
- Clearance — Sep 25
- Risk review — Oct 4
- Pre-bind — since Oct 14
- Offer — about Oct 30
- Bound — target Nov 15

Particulars visible:
- Legal business name: Pell Harbor Ferry Co.
- What they do: Passenger ferry
- State: Maine
- Home port: Portland
- Channel: Broker portal
- Billing type: Agency bill
- Effective: Nov 15, 2026
- Received: Sep 15, 2026, 10:20 AM
- Underwriter: Dev Malhotra

Indicated premium card:
- $66,500
- Total insured value: $4.82M
- Deductible: $25,000
- Loss experience: 6% credit
- Your commission: $8,313

The Quote tab shows a quote builder with insured-value slider and deductible selector.

## Source code visible in the video

The code panel title is `src/voyage.tsx`. The following TypeScript/GSAP fragment is transcribed from the visible lines. The video shows the code panel at a small resolution; punctuation/identifiers are transcribed as legibly as possible. No hidden imports, surrounding declarations or missing code are inferred.

```ts
// the boat sails the route to the next station
const place = () => {
  const L = prog.current.L;
  const p = base.current.getPointAtLength(L);
  const q = base.current.getPointAtLength(L + 2);
  const ang = Math.atan2(q.y - p.y, q.x - p.x) * 180 / Math.PI;
  gsap.set(boat.current, { x: p.x, y: p.y, rotation: ang + 6 });
  done.current.setAttribute('stroke-dasharray', `${L} ${total}`);
};

gsap.to(prog.current, {
  L: geo.lens[at], // how far along the route the stage sits
  duration: 1.25,
  ease: 'power3.inOut',
  onUpdate: () => schedule(place),
});
```

This is a partial source fragment, not the original full application source. The recording does not show the complete repository or the imports/declarations for `prog`, `base`, `boat`, `done`, `total`, `geo`, `at` and `schedule`.

## Included interactions in this reconstruction
- Sidebar navigation between Desk and Applications / Pipeline.
- Pipeline search and quick filters.
- Drag-and-drop cards between pipeline stages.
- Open Pell Harbor Ferry Co. application detail from its pipeline card.
- Application progress timeline.
- Quote tab with insured value slider and deductible selector; indicative premium recalculates locally.
- Save quote demo action.
- Create a new application in the Intake stage.
- Light/dark theme toggle.
- Favourites star toggle.
- Responsive layout for desktop, tablet and mobile.

## Files
- `index.html` — app shell and page markup.
- `styles.css` — theme, responsive layout, dashboard, kanban and detail screens.
- `app.js` — navigation, demo data, pipeline, quote controls and interactions.
- `README.md` — source observations, readable code fragment and run instructions.

## Accuracy / limitations
This is a frontend reconstruction from a short screen recording. The original visible app is a working insurance application workspace; the rest of the app source is not exposed. The TypeScript fragment above is the readable source shown in the video. Pipeline records, metrics and quote calculations in this reconstruction are sample/demo data. There is no insurer API, broker portal, document storage, authentication, database, actual underwriting, policy issuance or persistent quote backend.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
