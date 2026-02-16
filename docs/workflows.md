# Workflows – CapaInstaller Package Lifecycle

Denne workflow beskriver den anbefalede proces for at udvikle, teste og udrulle en CapaInstaller-pakke.

En CapaInstaller-pakke består af:
- En **Kit-mappe** (indhold + struktur)
- Et **Installationsscript**
- Et **Uninstallationsscript**
- En **Rebuild** proces, som genererer en Kit-fil (CapaInstallers zip-format)

---

# 1. Opret pakke

1. Opret ny pakke i CapaInstaller.
2. Generér standardstruktur (Kit mappe).
3. Navngiv pakken korrekt (følg conventions).

Resultat:
- En tom Kit-mappe klar til filer.
- Install- og Uninstall-script skabeloner.

---

# 2. Tilføj filer til Kit

1. Læg installationsfiler i Kit-mappen:
   - MSI
   - EXE
   - MST
   - Konfigurationsfiler
   - Scripts
2. Undgå unødvendige filer.
3. Kontrollér versionsnummer på installationsfil.

Vigtigt:
- Alt som install-scriptet refererer til skal ligge i Kit.
- Brug relative stier i scripts. `$PackageRoot\kit`

---

# 3. Rebuild Kit

Efter ændringer i Kit-mappen:

1. Kør **Rebuild**.
2. Verificér at Kit-filen bliver genereret korrekt.
3. Kontrollér at filstørrelse og timestamp ændres.

Rebuild konverterer Kit-mappen til CapaInstallers Kit-format (zip-baseret struktur).

⚠ Hvis du ændrer filer i Kit uden rebuild, vil ændringerne ikke blive inkluderet.

---

# 4. Udarbejd installationsscript

Install-scriptet skal:

- Installere applikationen silent
- Logge korrekt
- Returnere korrekt exit code
- Håndtere reboot korrekt
- Fejle tydeligt ved fejl

Typisk struktur:

1. Valider forudsætninger
2. Kør installation (MSI/EXE)
3. Kontroller exit code
4. Log resultat
5. Returnér korrekt status

Test:
- Test via CapaInstaller

---

# 5. Test installation

Test altid i denne rækkefølge:

1. Test på isoleret testmaskine
2. Test reinstall (kør to gange)
3. Test opgradering (hvis relevant)
4. Verificér:
   - Program installeret korrekt
   - Registry entries
   - Services
   - Genvej
   - Uninstall key
   - Version

Hvis noget fejler:
- Tjek log
- Ret script
- Rebuild hvis Kit er ændret
- Test igen

---

# 6. Udarbejd uninstall-script

Uninstall-scriptet skal:

- Fjerne applikationen silent
- Rydde eventuelle rester
- Returnere korrekt exit code
- Ikke fejle hvis programmet ikke er installeret

Test:
- Test uninstall direkte efter install
- Test uninstall på ældre version
- Test reinstall efter uninstall

---

# 7. Pilot-udrulning

Udrul aldrig direkte til alle.

Anbefalet model:

Fase 1 – Intern test
- 1–5 testmaskiner

Fase 2 – Begrænset pilot
- 10–20 maskiner
- Reelle brugere

Fase 3 – Udvidet udrulning
- 25–50%

Fase 4 – Fuldt rollout
- 100%

Overvåg:
- Fejlrate
- Exit codes
- Support tickets
- Performance

Stop udrulning ved kritiske fejl.

---

# 8. Ændringer efter udrulning

Ved rettelser:

1. Ret filer i Kit
2. Rebuild
3. Opdater script
4. Test igen
5. Genstart rollout i kontrolleret bølge

---

# 9. Definition of Done

En pakke er klar når:

- Install-script virker stabilt
- Uninstall-script virker stabilt
- Reinstall fungerer
- Exit codes håndteres korrekt
- Testet i pilotgruppe
- Dokumenteret korrekt

---

# 10. Typiske fejl

- Glemmer rebuild efter filændring
- Hardcoded paths i script
- Forkert exit code håndtering
- Ikke testet uninstall
- Udruller direkte til alle uden pilot
