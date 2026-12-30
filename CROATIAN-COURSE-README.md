# Croatian CourseForge course

This is the runnable Croatian learner-facing course. It has 17 video lessons. All 17 have their finished Croatian video with Croatian subtitles, in `confirmed-videos/`.

## Run it

Requirements: Node.js and npm.

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite, normally `http://localhost:3000`.

`npm run build` does not include the videos at the moment, because `confirmed-videos/` is outside `public/`. Use `npm run dev` to watch the course.

## Course files

- `index.html` — the Croatian interactive learner course
- `confirmed-videos/` — the finished videos (MP4, 1920×1080, 60 fps) and their subtitles (WebVTT)

## Videos

| File | Lesson | Lesson id |
|---|---|---|
| `00-Uvod` | Uvod | 16944 |
| `01-Sigurna-uporaba` | Sigurna uporaba generativnog modela | 16909 |
| `02-Etika-i-odgovornost` | Etika i odgovornost | 16908 |
| `03-Registracija` | Registracija na platformi | 16898 |
| `04-Oblikovanje-upita` | Oblikovanje upita | 16910 |
| `05-Zero-shot` | Tehnika zero-shot | 16900 |
| `06-Few-shot` | Tehnika few-shot | 16902 |
| `07-Zadavanje-uloge` | Zadavanje uloge | 16906 |
| `08-Ulazni-i-izlazni-formati` | Ulazni i izlazni formati | 16899 |
| `09-Postupno-rjesavanje` | Tehnika postupnog rješavanja | 16927 |
| `10-Naknadne-upute` | Naknadne upute | 16928 |
| `11-Provjera-odgovora` | Provjera odgovora | 16911 |
| `12-Navodenje-uporabe-modela` | Kako navesti sadržaj iz generativnog modela | 16912 |
| `13-Pristranost` | Pristranost u odgovorima | 16940 |
| `14-Neprimjereni-odgovori` | Neprimjereni odgovori | 16933 |
| `15-Osobna-primjena` | Primjena u osobnom životu | 16929 |
| `16-Poslovna-primjena` | Primjena u poslu | 17021 |

In the course, `16-Poslovna-primjena` comes before `15-Osobna-primjena`.

To add a video, put its `.mp4` and `.vtt` with the same name into `confirmed-videos/` and add the lesson id and the name to `confirmedVideos` in `index.html`.

## Known gaps

Two infographic pictures are missing, so their pages show a broken picture:

- `assets/Generativna_AI__Arhitektura_i_primjena.png`
- `Primjene_generativne_umjetne_inteligencije.png`
