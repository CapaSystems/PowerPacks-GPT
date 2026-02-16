# Conventions

Dette dokument beskriver standarder (“conventions”) for CapaInstaller PowerPacks: navngivning, scripts, exit codes, logging, sikkerhed og testkrav.

---

## Package naming and versioning

### Standard format
- Pakker navngives som:
  **`<Navn> <Version>`**

### Standard version
- Standardversion er **`v1.0`** når en pakke oprettes.

### Anbefalet version-strategi
1) **Brug softwarets rigtige versionsnummer** (foretrækkes)
   - Eksempel: `7-Zip v24.09`
   - Eksempel: `Microsoft Edge v122.0.2365.92`

2) Hvis software-version ikke passer til pakke-version (eller ikke er meningsfuld):
   - Brug **år og måned** for pakkens udgivelse: **`YYYY.MM`**
   - Eksempel: `MyApp v2025.06`

**Do**
- Hold versionen synlig i pakkenavnet.
- Lav en pakke med nyt versionnummer ved hver større opdatering (fx ny softwareversion eller væsentlige ændringer i install/uninstall).

**Don’t**
- Brug “v1.0” i længere tid end nødvendigt, hvis pakken reelt følger et produkt med versionsnumre.

---

## Script structure

### Templates
Scripts skal baseres på de officielle templates:

- `templates/PowerPack-template/Basic_Template_Install.ps1`
- `templates/PowerPack-template/Basic_Template_Uninstall.ps1`

**Regel**
- Start altid fra template og tilpas derfra (så pakker får ensartet logging/flow/fejlhåndtering).

---

## Exit codes and failure handling

### Fejl / stop pakke
- Brug **`Exit-PSScript`** for at få pakken til at fejle (kontrolleret stop).

### Understøttede exit codes
Følgende exit codes er understøttet og bør anvendes bevidst:

- `0`    = `SUCCESS`
- `3010` = `SUCCESS_REBOOT_REQUIRED`
- `3011` = `SUCCESS_RESTART_REQUIRED`
- `3326` = `PACKAGE_CANCELLED_RETRY_LATER`
- `3330` = `PACKAGE_ALREADY_INSTALLED`

**Do**
- Returnér en af de understøttede codes, når det giver mening (fx 3010 ved reboot).
- Brug `Exit-PSScript` når der er en reel fejl, der skal markeres som failure.

**Don’t**
- Skjul fejl ved at returnere `0`, hvis installation/uninstall reelt fejlede.

---

## Logging

### Standard logging
- Brug de indbyggede kommandoer når muligt (templates hjælper med dette).

### Manuel logging (hvis du ikke bruger indbyggede kommandoer)
- Husk at logge til CapaInstaller job-loggen via:
  - **`$cs.Job_WriteLog`**

**Do**
- Log vigtige checkpoints: start, hvad der installeres, exit codes, og afslutning.
- Log fejl med tydelig årsag + hvad der blev forsøgt.

**Don’t**
- Skriv kun til console og forvent at det dukker op i job-loggen.

---

## Secrets and credentials

### Klartekst er forbudt
- Læg **aldrig adgangskoder i klar tekst** i scripts.

### Brug masking
- Brug i stedet **maskering** af credentials/secrets (så de ikke lækkes i logs eller i kode).

**Do**
- Behandl alt som kan være sensitivt som secret (passwords, tokens, keys).
- Sørg for at logs ikke kan afsløre hemmeligheder.

**Don’t**
- Hardcode passwords eller tokens i scripts eller i filer i Kit.

---

## Testing requirements

### Minimum testkrav
- **Installation og afinstallation skal altid testes på en testmaskine** før udrulning i produktion.

**Do**
- Test både install og uninstall som separate scenarier.
- Verificér at uninstall kan køre uden at efterlade “rod”, hvis det er relevant for pakken.

**Don’t**
- Udrul til produktion uden at have gennemført test på mindst én testmaskine.

---

## Quick checklist (før udrulning)

- [ ] Pakkenavn følger: `<Navn> <Version>`
- [ ] Version er enten softwareversion eller `YYYY.MM`
- [ ] Install-script baseret på `Basic_Template_Install.ps1`
- [ ] Uninstall-script baseret på `Basic_Template_Uninstall.ps1`
- [ ] Exit codes følger listen over understøttede codes
- [ ] Fejl håndteres med `Exit-PSScript`
- [ ] Logging sker via indbyggede kommandoer eller `$cs.Job_WriteLog`
- [ ] Ingen secrets i klar tekst (masking bruges)
- [ ] Install + uninstall testet på testmaskine
