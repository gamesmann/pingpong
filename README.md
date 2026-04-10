```markdown
# 🏓 Ping Pong AI - Python Edition

Et klassisk Ping Pong-spill utviklet i Python ved bruk av `pygame`-biblioteket. Spillet lar deg spille mot en datastyrt motstander med justerbar vanskelighetsgrad.

## 🚀 Funksjoner

* **Menysystem:** Start spill, velg vanskelighetsgrad eller avslutt.
* **Vanskelighetsgrader:** Velg mellom **Easy**, **Medium** og **Hard** (påvirker AI-hastighet og ballfart).
* **Poengoversikt:** Sanntidsoppdatering av poeng for både spiller og AI.
* **Optimalisert Kode:** Bruker typehinting, funksjonell oppdeling og effektiv kollisjonslogikk.

## 🛠 Installasjon

For å kjøre koden lokalt må du ha Python installert.

1. **Installer Pygame:**
   ```bash
   pip install pygame
   ```

2. **Kjør spillet:**
   ```bash
   python navnet_på_filen_din.py
   ```

## 🎮 Hvordan Spille

* **Pil Opp / Pil Ned:** Beveg din padle (venstre side).
* **ESC:** Gå tilbake til hovedmenyen.
* **Mål:** Treff ballen slik at den går forbi motstanderens padle.

### Vanskelighetsgrader:
* **Easy (E):** Langsom AI og rolig ballfart.
* **Medium (M):** Standard hastighet.
* **Hard (H):** Lynrask AI og høy ballfart – for de viderekomne!

## 📦 Pakking til EXE

Hvis du vil dele spillet som en kjørbar fil (`.exe`) for Windows, kan du bruke `PyInstaller`.

1. **Installer PyInstaller:**
   ```bash
   pip install pyinstaller
   ```

2. **Opprett EXE-fil:**
   Kjør følgende kommando i terminalen i prosjektmappen:
   ```bash
   pyinstaller --noconsole --onefile navnet_på_filen_din.py
   ```
3. Den ferdige filen vil ligge i mappen `/dist`.

## 💻 Teknisk Informasjon

Dette prosjektet demonstrerer bruk av:
* **Typehinting:** Alle variabler og funksjoner er definert med typer for bedre kodestabilitet.
* **Loop-logikk:** AI-bevegelse er beregnet gjennom egne iterasjoner.
* **Modularitet:** Spillet er delt inn i dedikerte funksjoner for meny, spilloppdatering og tegning.

---
Laget med 🐍 Python og Pygame.
```
