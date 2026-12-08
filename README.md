# Schokoladen-Tour Hamburg

Private Geschenk-Tourenseite (statisch, mobile-first). Alle Bilder sind als Base64 direkt in `index.html` eingebettet – die Seite besteht aus genau einer Datei.

## Live schalten (Vercel)
1. Auf https://vercel.com/new das Repo `dietmardath/schoko-tour` importieren.
2. Kein Build-Command nötig, Output-Verzeichnis: `/` (Root, nur `index.html`).
3. Fertige URL lautet dann: `https://schoko-tour.vercel.app` – genau die URL, für die der QR-Code auf der Geschenkkarte erzeugt wurde.
   Falls Vercel eine andere Subdomain vergibt: `qr.png` auf der Karte neu erzeugen (https://schoko-tour.vercel.app ersetzen durch die echte URL).

## Dateien
- `index.html` – die Tourenseite (mit eingebetteten Bildern)
- `karte.html` + `qr.png` – Quelle der druckfertigen Geschenkkarte (A6, PDF separat vorhanden)
