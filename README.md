# CA$HANOVA BULHAR – fanouškovský web

Tento projekt je jednoduchý **fanouškovský web v češtině**, vytvořený jako školní úkol pomocí AI
nástroje **ChatGPT (model GPT-5.1 Thinking)**.

Cílem bylo:

- vytvořit web v češtině,
- mít **minimálně tři stránky**,
- zdokumentovat postup tvorby pomocí AI (prompty, nástroj),
- popsat technologie, které AI použila.

---

## Struktura webu

- `index.html` – úvodní stránka (hero, stručný přehled, odkazy na další stránky).
- `music.html` – přehled hudby:
  - poslední album **CA$HFLOW** (Spotify embed),
  - sekce **Top tracky** (odkazy na konkrétní skladby),
  - výběr hlavních alb (diskografie).
- `tour.html` – koncerty a galerie:
  - seznam několika koncertů (ukázkové termíny),
  - **fotogalerie** včetně mojí fotky z Fabricu (Soubor `img/cashanova_fabric_ostrava.jpg`).
- `bio.html` – bio & sociální sítě:
  - krátká biografie CA$HANOVA BULHAR,
  - přehled sociálních sítí (Instagram, Spotify, YouTube, X/Twitter, Facebook, YouTube Music).
- `style.css` – společné styly pro všechny stránky.
- `script.js` – jednoduchá interaktivita (mobilní menu, animace při scrollování).
- `img/` – složka s obrázky (např. `cashanova_fabric_ostrava.jpg`).

---

## Technologie

### Frontend

- **HTML5**
  - sémantické značky (`header`, `main`, `section`, `footer`, `nav`, `figure`, `figcaption`),
  - více stránek propojených pomocí `<a href="...">`,
  - vložené Spotify přehrávače pomocí `<iframe>`.

- **CSS3**
  - moderní layout pomocí **CSS Grid** a **Flexboxu**,
  - proměnné přes `:root` (barevné schéma, radiusy, stíny),
  - responzivní design přes `@media` queries,
  - efekty: přechody (`transition`), stíny (`box-shadow`), **gradients** a **glassmorphism** (průhledná navigace),
  - společný dark-theme vzhled pro všechny stránky.

- **JavaScript (vanilla JS)**
  - mobilní hamburger menu (přidávání/odebírání třídy `active` na `<nav>`),
  - smooth scroll pro odkazy na kotvy (pokud existuje cílový element),
  - animace sekcí při scrollování pomocí API **IntersectionObserver** (přidání třídy `animate`).

- **Externí knihovny**
  - [Font Awesome](https://cdnjs.com/) – ikony (Instagram, Spotify, YouTube, X/Twitter atd.),
  - **Spotify Embed** – přehrávač alb a playlistů vložený přes `<iframe>`.

---

## Jak jsem použil AI (ChatGPT)

### Nástroj

- **ChatGPT (OpenAI, model GPT-5.1 Thinking)** v prohlížeči.
- S ním jsem postupně v několika krocích nechal vygenerovat:
  - návrh struktury webu a obsah jednotlivých sekcí,
  - HTML šablony pro stránky,
  - společný moderní CSS vzhled,
  - JavaScript pro mobilní menu a animace,
  - tento soubor `README.md`.

### Ukázka promptů

1. **První zadání (jednostránkový web)**  
   „Vytvoř mi moderní web v češtině o českém rapperovi Ca$hanova Bulhar, použij HTML, CSS a JavaScript, udělej sekce
   Hudba, Koncerty, Sítě, ať to vypadá fakt dobře.“

2. **Rozšíření o aktuálnější informace**  
   „Uprav web tak, aby obsahoval aktuální alba, koncerty, sociální sítě a přidej sekci Top tracky.“

3. **Přidání vlastní fotky**  
   „Tady je moje fotka z koncertu ve Fabricu, přidej ji do galerie a vysvětli, kam ji mám uložit ve struktuře projektu.“

4. **Požadavek na vícestránkový web a dokumentaci**  
   „Předelej web tak, aby měl minimálně tři samostatné stránky (index, hudba, koncerty, bio), zachovej design,
   přidej README a napiš v něm, jaké technologie a AI nástroje byly použity.“

AI podle toho generovala kód, který jsem pak:

- zkopíroval do souborů (`index.html`, `music.html`, `tour.html`, `bio.html`, `style.css`, `script.js`),
- případně drobně upravil (např. názvy souborů, přidání vlastní fotky).

---

## Jak spustit projekt

1. Stáhni/zkopíruj všechny soubory do jedné složky.
2. Do složky `img/` vlož fotku z Fabricu a pojmenuj ji **`cashanova_fabric_ostrava.jpg`**.
3. Otevři `index.html` v libovolném moderním prohlížeči (Chrome, Edge, Opera…).
4. Odkazy v horním menu přepínají mezi stránkami **Domů / Hudba / Koncerty / Bio & sítě**.

---

## Poznámka k aktuálnosti informací

- Web je fanouškovský a vznikl jako **školní projekt**.
- Konkrétní seznam koncertů, dat nebo alb se může změnit – pro reálné aktuální info je potřeba sledovat
  oficiální profily na sociálních sítích a Spotify.
