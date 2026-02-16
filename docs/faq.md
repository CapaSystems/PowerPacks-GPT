# FAQ – CapaInstaller PowerPacks

Denne FAQ indeholder de mest almindelige spørgsmål og fejl ved udvikling og udrulning af CapaInstaller pakker.

---

## Min ændring virker ikke – hvad er der galt?

Har du husket at **rebuild Kit** efter ændring af filer i Kit-mappen?

Ændringer i Kit bliver først en del af pakken efter rebuild.

Tjek:
- Har du kørt rebuild?
- Er Kit-filen opdateret (timestamp/størrelse)?

---

## Installationen fejler uden tydelig fejl

Tjek følgende:

1. Er exit code håndteret korrekt?
2. Bruges `Exit-PSScript` ved fejl?
3. Er der logging via `$cs.Job_WriteLog`?
4. Kører installationen silent?
5. Er alle filer til stede i Kit?

Tjek altid CapaInstaller job-log først.

---

## Pakken installerer fint manuelt, men fejler i CapaInstaller

Ofte skyldes det:

- Scriptet virker kun i bruger-kontekst
- Manglende relative paths
- Manglende filer i Kit
- Rettigheder (SYSTEM context)

Test altid i samme kontekst som pakken kører i.

---

## Hvornår skal jeg bruge 3010?

Brug `3010` når installationen kræver reboot for at være fuldt gennemført.

3010 er ikke en fejl – det betyder:
SUCCESS_REBOOT_REQUIRED

Returnér ikke `0` hvis reboot er påkrævet.

---

## Hvad er forskellen på 3010 og 3011?

- `3010` = SUCCESS_REBOOT_REQUIRED
- `3011` = SUCCESS_RESTART_REQUIRED

Brug den kode som matcher softwareleverandørens dokumentation.

---

## Hvordan får jeg pakken til at fejle korrekt?

Brug:
Exit-PSScript

Returnér ikke `0` ved fejl.

---

## Skal uninstall altid implementeres?

Nej, men det anbefales.

Alle pakker skal have et uninstall-script baseret på:
Basic_Template_Uninstall.ps1

---

## Må uninstall fejle hvis programmet ikke er installeret?

Nej.

Hvis programmet ikke findes, bør uninstall håndteres kontrolleret og ikke markeres som fejl.

---

## Hvorfor virker min uninstall ikke?

Tjek:

- Er uninstall silent?
- Er korrekt uninstall-string brugt?
- Er version ændret siden pakken blev lavet?
- Testede du uninstall efter install?

---

## Må jeg lægge adgangskoder direkte i scriptet?

Nej.

Brug maskering – læg aldrig secrets i klar tekst i scripts.

---

## Hvad skal altid testes før produktion?

Minimum:

- Installation
- Afinstallation

Begge skal testes på testmaskine før udrulning.

---

## Må jeg udrulle direkte til alle maskiner?

Nej.

Brug kontrolleret udrulning i faser:
1. Få testmaskiner
2. Pilotgruppe
3. Gradvis udvidelse
4. Fuld udrulning

Stop ved kritiske fejl.

---

## Hvad er den mest almindelige fejl?

- Glemmer rebuild
- Manglende logging
- Forkert exit code
