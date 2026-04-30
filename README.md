# SelfOS — Osobní systém růstu

Statická webová aplikace pro každodenní produktivitu, návyky a osobní rozvoj.

## Nasazení na Vercel přes GitHub

```bash
git init
git add .
git commit -m "init: SelfOS"
git remote add origin https://github.com/TVOJE_JMENO/selfos.git
git push -u origin main
```

Pak na vercel.com → Add New → Project → vyber repo → Deploy.

**Žádné závislosti. Žádný build. Deploy za ~10 sekund.**

## Soubory

| Soubor | Popis |
|---|---|
| `index.html` | Celá aplikace (single-file) |
| `manifest.json` | PWA manifest |
| `sw.js` | Service Worker (offline podpora) |
| `icon-192.png` | PWA ikona 192×192 |
| `icon-512.png` | PWA ikona 512×512 |
| `apple-touch-icon.png` | iOS ikona 180×180 |
| `favicon.png` | Favicon |
| `vercel.json` | Vercel konfigurace (headers + routing) |

## PWA — přidání na plochu

### iOS Safari
Otevři URL → sdílet → "Přidat na plochu"

### Android Chrome
Otevři URL → menu → "Přidat na plochu" nebo banner automaticky

## Funkce

- TOP priorita dne s inline editací
- Návyky se streaky a 28denní vizualizací
- Hloubkový večerní deník s hlasovým zápisem
- Focus mode (Pomodoro, 5–60 min)
- Přehled statistik
- Plán na zítra
- Tři barevná témata (Void, OLED, Slate)
- Nastavení: přezdívka, persona, zaměření
- LocalStorage persistence — data zůstávají v prohlížeči
- PWA — funguje offline po prvním načtení
