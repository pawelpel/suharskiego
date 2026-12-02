<p align="center">
  <img src="logo/logo-256.webp" width="160" alt="Suharskiego logo">
</p>

<p align="center">
  <img src="logo/logo_text-640.webp" width="420" alt="Suharskiego">
</p>

<p align="center">
  <em>Tylko suche żarty oraz gry słowne w postaci rysunkowej.</em><br>
  Only dry jokes and wordplay, drawn by hand.
</p>

<p align="center">
  🌐 <a href="https://suharskiego.pl">suharskiego.pl</a>
</p>

---

## What is this?

The home of **Suharskiego**: a collection of hand-drawn Polish dad jokes (*suchary*).
The bad ones. The ones that make you groan before you laugh. 🥖

Each drawing comes in two slides: the first asks the question, the second gives
the punchline. You can scroll through them on the site, open the original post
on Instagram or copy a direct link to share with a friend who deserves it.

> ⚠️ Every joke here is in Polish. Most of them don't survive translation, and
> some barely survived being drawn.

## Taste test 🥁

Try to guess before you click.

**Dlaczego z piekarni słychać głośną muzykę w czasie ciszy nocnej?**
<details><summary>Puenta</summary>

Bo chleb graham. 🍞🎸
</details>

**Co mówi ojciec do syna, gdy chce zamordować go odkurzaczem?**
<details><summary>Puenta</summary>

Dyson! 🌀
</details>

**Skąd pochodzi długi, wyrzucony do śmietnika sznurek?**
<details><summary>Puenta</summary>

Z Koszalina. 🧵🗑️
</details>

**Jak nazywa się sklep, w którym możesz wyspowiadać się po angielsku?**
<details><summary>Puenta</summary>

Sinsay. 🛍️🙏
</details>

**Gdzie się pochowali żołnierze na początku wiosny?**
<details><summary>Puenta</summary>

W bazie. 🌸🪖
</details>

**Czego nie może zabraknąć na okręcie bojowym, na którym stacjonują zwierzęta?**
<details><summary>Puenta</summary>

Lotniskowiec. 🦊🚢
</details>

And the classic English-Polish crossover:

> **Windy** – ty zmienisz piętro, a Anglikowi wiatr może porwać czapkę. 🛗💨

<p align="center">
  <img src="jokes/bo_chleb_graham/1-720.webp" width="320" alt="Dlaczego z piekarni słychać głośną muzykę w czasie ciszy nocnej?">
  <img src="jokes/bo_chleb_graham/2-720.webp" width="320" alt="Bo chleb graham">
</p>

The rest (40+ of them) wait on [suharskiego.pl](https://suharskiego.pl).

## How it's built

No framework, no build step, just a static site served from GitHub Pages.

| File | What it does |
| --- | --- |
| `index.html` | Page shell and the drawing card template |
| `drawings.json` | The list of jokes: images, alt texts, Instagram links |
| `script.js` | Loads the drawings, lazy-loads images, runs the carousels and link copying |
| `color-changer.js` | Tints the background to match the drawings on screen |
| `styles.css` | Styles |
| `logo/` | Logo sources (`.PNG`) and their WebP variants |
| `jokes/<name>/` | Drawings: `1.jpg` (question), `2.jpg` (punchline), plus WebP variants |
| `optimize_images.py` | Converts new drawings to JPG and generates the 720/1080/1440 px WebP variants |
| `add_id_to_drawing.py` | Fills in each entry's `id` from its Instagram URL |

### Run it locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

A local server is needed because the page fetches `drawings.json`.

### Add a new suchar

1. Put the drawings in `jokes/<nazwa_suchara>/` as `1.png` (question) and `2.png` (punchline).
2. Generate the JPG and WebP versions:
   ```bash
   pip install Pillow
   python3 optimize_images.py
   ```
3. Add an entry at the top of `drawings.json`:
   ```json
   {
       "image_1": "jokes/nazwa_suchara/1.jpg",
       "image_1_alt": "Pytanie...",
       "image_2": "jokes/nazwa_suchara/2.jpg",
       "image_2_alt": "Puenta",
       "instagram": "https://www.instagram.com/p/POST_ID/",
       "id": "POST_ID"
   }
   ```
   For a single-slide joke, set `image_2` and `image_2_alt` to `null`.
4. Commit, push, and wait for the groans.

---

<p align="center">
  <img src="logo/logo-96.webp" width="48" alt=""><br>
  <sub>Made with ☕ and zero shame.</sub>
</p>
