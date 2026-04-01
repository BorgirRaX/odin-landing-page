# Portfolio Project Plan — jimy.

## Overview
Personal portfolio website dengan vibe **playful + cool + misterius (sigma)**.
Stack: Vue 3 + Vite + Tailwind CSS
Target: Frontend developer heading to Web3

---

## Color Palette

| Token | Hex |
|---|---|
| Background | `#0F1721` |
| Surface / Card | `#0A0F18` |
| Primary blue | `#4A9ECC` |
| Ice blue | `#D4EEFF` |
| Sigma blue | `#152232` |
| Navy | `#060C14` |
| Aksen | `#F0F8FF` |
| Teks body | `#F0F8FF` (putih) |
| Teks muted | `#7EC4E8` |

Default: **dark mode**, tersedia light mode toggle.

---

## Struktur Komponen

```
src/
├── components/
│   ├── NavBar.vue
│   ├── HeroSection.vue
│   ├── AboutSection.vue
│   ├── SkillsSection.vue
│   ├── ProjectsSection.vue
│   └── ContactSection.vue
├── App.vue
└── main.js
```

---

## Sections

### 1. NavBar
- Logo: `jimy.` — warna primary blue `#4A9ECC`
- Links: about · skills · projects · contact
- Toggle: light/dark mode
- Behavior: sticky, blur backdrop saat di-scroll (`backdrop-filter: blur`)

---

### 2. Hero
**Tagline:**
> "I build things. Some of them even work.
> The rest is still loading..."

- Badge: `available for work`
- Subtitle: "Frontend developer heading to Web3. Based in Semarang, roots in Kalimantan."
- CTA: `see my work` (primary button) + `say hi` (secondary button)

---

### 3. About
**Teks:**
> I build websites.
>
> Grew up between Temanggung and Kalimantan, son of a farmer who's better at growing crops than I am at shipping projects. Helped build a coffee shop — literally, like moved furniture, debated menu choices, and somehow ended up making their website too. Pixel art enthusiast, quietly obsessed with Web3.
>
> The goal? Build cool things, own a company someday, and make my dad proud. The crops can wait.

- Teks body: `#F0F8FF`
- Highlight/strong: `#4A9ECC`

---

### 4. Skills
Layout: **dua kolom dengan divider vertikal**

| I speak | Still loading... |
|---|---|
| HTML | Solidity |
| CSS | ethers.js |
| JavaScript | React |
| Vue 3 | |
| Tailwind | |
| Git | |
| Python | |

- Chip "I speak": border solid `#152232`, teks `#D4EEFF`
- Chip "Still loading...": border dashed `#152232`, teks `#7EC4E8`

---

### 5. Projects
Layout: **Bento grid (asimetris)**
- Grid: 3 kolom × 2 baris
- Background tiap cell: screenshot/mockup project asli
- Hover effect: border berubah ke `#4A9ECC`
- Tiap card: nama project + tech stack + link (visit site / view repo)

| Project | Tech | Link |
|---|---|---|
| Naka Coffee | HTML · CSS · JS | visit site |
| BurgerCuanBot | Python · Telegram API | view repo |
| GoProduktif | Vue 3 · Tailwind | visit site |
| Odin Recipes | HTML · CSS | view repo |

---

### 6. Contact
**Headline:**
> "Let's build something. Or just say hi."

Platform: Email · GitHub · Telegram · X
Style: pill buttons, border `#152232`, teks `#4A9ECC`

---

## Animasi (implement setelah struktur selesai)
- [ ] Hero text: fade-in per baris / typewriter effect
- [ ] Skill chips: staggered fade-in saat scroll
- [ ] Bento cards: hover scale + border glow
- [ ] Navbar: blur backdrop saat scroll
- [ ] Custom cursor: dot kecil `#4A9ECC` ngikutin mouse

---

## Deploy
- Sementara: Netlify (preview)
- Final: domain sendiri / VPS (TBD)

---

## Progress

- [x] Diskusi desain & konten
- [x] Setup Vue 3 + Vite + Tailwind
- [x] Struktur komponen
- [x] NavBar
- [ ] HeroSection
- [ ] AboutSection
- [ ] SkillsSection
- [ ] ProjectsSection
- [ ] ContactSection
- [ ] Light mode toggle
- [ ] Animasi
- [ ] Deploy
