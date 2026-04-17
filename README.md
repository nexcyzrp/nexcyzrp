# NEXCYZ RP — FiveM Server Website

Multi-stránkový web pro český FiveM roleplay server **NexcyzRP**.

## 📂 Struktura

```
/
├── index.html       ← Úvod (uvítání, info o serveru)
├── novinky.html     ← Novinky + countdown do spuštění
├── pravidla.html    ← Kompletní pravidla serveru
├── frakce.html      ← Frakce a podniky
└── styles.css       ← Sdílené styly
```

## 🚀 Nasazení na GitHub Pages

### 1. Vytvoř si repozitář
1. Přihlaš se na [github.com](https://github.com)
2. Klikni **+** → **New repository**
3. Pojmenuj ho `tvojejmeno.github.io` (nahraď `tvojejmeno` tvým GitHub jménem)
4. Nastav na **Public**
5. Klikni **Create repository**

### 2. Nahrej všechny soubory
- Klikni **Add file** → **Upload files**
- Přetáhni tam **všech 5 souborů** (`index.html`, `novinky.html`, `pravidla.html`, `frakce.html`, `styles.css`)
- Dole klikni **Commit changes**

> ⚠️ **Důležité:** Všechny soubory musí být v kořenovém adresáři repa (ne ve složce).

### 3. Aktivuj GitHub Pages
- Jdi do **Settings** → **Pages** (levé menu)
- V sekci **Branch** vyber `main` a složku `/ (root)`, klikni **Save**
- Za 1–2 minuty bude web dostupný na `https://tvojejmeno.github.io`

## ✏️ Co si můžeš upravit

### Základní údaje

| Co | V jakém souboru |
|---|---|
| Připojovací IP `connect 83.150.218.84:40032` | `index.html` (hledej `connectBox`) |
| Datum spuštění `17. 4. 2026` | `index.html`, `novinky.html` |
| Čas spuštění pro countdown | `novinky.html` — hledej `launchDate = new Date('2026-04-17T18:00:00+02:00')` |
| Další novinky | `novinky.html` — přidávej nové `news-card` bloky |
| Pravidla | `pravidla.html` |
| Frakce | `frakce.html` |

### Změna barev

Otevři `styles.css`, nahoře najdeš CSS proměnné:

```css
--purple: #9d4edd;           /* hlavní fialová */
--purple-bright: #c77dff;    /* světlá fialová (svícení) */
--purple-deep: #5a189a;      /* tmavá fialová */
--bg: #07030d;               /* černé pozadí */
```

Když změníš tyhle 4 hodnoty, přebarví se celý web automaticky.

### Přidání nové novinky

V `novinky.html` najdi sekci `<div class="news-grid">` (nebo `empty-state` div) a přidej:

```html
<article class="news-card">
  <div class="news-date">
    <span>15 / 04 / 2026</span>
    <span class="news-tag">UPDATE</span>
  </div>
  <h3>Název novinky</h3>
  <p>Text novinky...</p>
</article>
```

### Přidání/změna frakce

V `frakce.html` najdi příslušnou kategorii a přidej kartu:

```html
<div class="faction-card">
  <div class="faction-icon">🔧</div>
  <div class="faction-name">Jméno frakce</div>
  <div class="faction-desc">Krátký popis</div>
</div>
```

Pro **volné** frakce přidej třídu `available`:
```html
<div class="faction-card available">
```

## 🎨 Features webu

- **Countdown** na stránce novinek — automaticky odpočítává do spuštění serveru (17. 4. 2026, 18:00)
- **Copy-to-clipboard** — kliknutí na `connect` IP na úvodu zkopíruje příkaz
- **Responsivní** — funguje na mobilu i desktopu
- **Sticky TOC** — na stránce pravidel je na pc boční navigace s aktivním zvýrazněním při scrollování
- **Scroll animace** — jemné reveal efekty při scrollování

## 💡 Tipy

- **Vlastní doména** (např. `nexcyzrp.cz`): v GitHub **Settings → Pages → Custom domain** přidáš svoji doménu a u registrátora nastavíš DNS záznamy (A record na GitHub Pages IP)
- **Odkazy na Discord/TikTok**: v každém souboru ve footeru najdeš `<ul class="footer-links">` — nahraď `#` reálnými URL
- **Update countdown po spuštění**: po 17. 4. countdown sám ukáže „SERVER JE ŽIVÝ" — pak můžeš sekci v `novinky.html` nahradit něčím jiným

---

**Cache tip:** Po každé úpravě a push na GitHub může trvat 1–2 minuty, než se změny projeví. Pokud nevidíš změny, zkus Ctrl+F5 (hard refresh).
