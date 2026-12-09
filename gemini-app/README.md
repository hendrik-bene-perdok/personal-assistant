# Installatiehandleiding: Personal Assistant (`@pa`) in de Gemini App

Deze handleiding legt stap voor stap uit hoe je de geoptimaliseerde **`pa`**-skill installeert in de Gemini app, koppelt aan je Google Drive-map en dagelijks gebruikt op zowel desktop als mobiel.

---

## Overzicht van deze map

- `pa/` — **De uploadmap voor de Gemini app** (de mapnaam `pa` moet exact gelijk blijven aan `name: pa` in `SKILL.md`):
  - `SKILL.md` — Centrale router, stijl- en kwaliteitsregels, ACT-spiegeling, Spar Mode en Google Drive CRUD Write Gate.
  - `dagstart.md` — 4-staps Dagstart, energiescore (1-10) en O-S-A priming.
  - `reframe.md` — 8-stappen Socratische cognitieve herkadering (ACT).
  - `feedback.md` — 6-stappen *Ruimte Teruggeven* voor collega's en teamceremonies/retro's.
  - `doelen-en-focus.md` — SMART/OKR doelvorming, 5/25 focusfilter en kwartaal-roadmaps.
  - `reflectie-en-review.md` — Logboek, periodieke reviews, stagnatie-/gap-analyse en energietrends.
- `README.md` — Deze installatiehandleiding (staat bewust buiten `pa/` zodat hij niet mee-uploadt in de skill).

---

## Stap 1: Haal de map `pa/` binnen op je computer

Het uploaden van een skill-map met referentiebestanden kan alleen via een computer (in de browser op `gemini.google.com` of in de Gemini Mac-app). Zodra de skill daar is aangemaakt, werkt `@pa` automatisch óók in de mobiele Gemini app op je telefoon.

1. Haal de nieuwste versie van deze repository binnen op je computer:
   ```bash
   git pull origin main
   ```
2. Controleer dat de map `gemini-app/pa` aanwezig is en uitsluitend de zes `.md`-bestanden bevat.
   - *Let op voor macOS*: Verwijder eventuele verborgen `.DS_Store`-bestanden uit `gemini-app/pa` als je de map eerst in Finder hebt geopend (`rm -f gemini-app/pa/.DS_Store`), want verborgen systeembestanden kunnen een map-upload in Gemini blokkeren.

---

## Stap 2: Richt je Google Drive Workspace in

1. Maak op **Google Drive** één vaste hoofdmap aan, bijvoorbeeld `PA Workspace`, met twee submappen:
   - `PA Workspace/logboek/`
   - `PA Workspace/doelen/` (en daarbinnen optioneel `PA Workspace/doelen/archief/`)
2. Zet je vier kernbestanden klaar in `PA Workspace/` (kopieer je bestaande bestanden uit je lokale `workspace/`-map of gebruik de kant-en-klare basistemplates onderaan deze handleiding):
   - `focus.md`
   - `profiel.md` (en optioneel `rolbeschrijving.md`)
   - `act-profile.md`
   - `logboek/YYYY-MM-logboek.md` (bijvoorbeeld `2026-12-logboek.md`)
3. *Tip als je met Google Docs werkt in plaats van losse `.md`-bestanden*: Open een Google Doc en zet eenmalig via **Extra -> Voorkeuren -> Markdown inschakelen** aan. Dan herkent Google Docs automatisch koppen, lijsten, tabellen en selectievakjes (`- [ ]`).

---

## Stap 3: Zet Gekoppelde Apps (Connected Apps) aan in Gemini

Om `@pa` rechtstreeks bestanden op Google Drive te laten lezen en bijwerken (CRUD) en optioneel je agenda te laten zien tijdens een dagstart:

1. Ga op je computer naar `https://gemini.google.com` (ingelogd met hetzelfde Google-account als je Google Drive).
2. Controleer dat **Activiteit bewaren (Keep Activity)** aanstaat; zonder die instelling heeft Gemini geen toegang tot Google Workspace-koppelingen.
3. Open **Instellingen (Settings) -> Gekoppelde apps (Connected Apps / Apps)** en schakel **Google Workspace** (specifiek **Google Drive / Google Docs** en desgewenst **Google Agenda**) in.

---

## Stap 4: Upload de `pa`-skill en koppel je Drive-bestanden

1. Open op `https://gemini.google.com` het linkerzijpaneel.
2. Klik op **Aanpassen (Customize) -> Skills** (zie je *Aanpassen* niet direct, klik dan eerst op **Meer / More** of kijk onder **Instellingen -> Skills**).
3. Klik op **Maken (Create) -> Uploaden (Upload)** en kies **Map uploaden**:
   - Selecteer de map **`pa`** (uit `gemini-app/pa`).
   - *Alternatieve route (als jouw interface alleen een enkel bestand bij 'Nieuw' toont)*: Maak eerst handmatig een skill genaamd `pa` aan (of upload alleen `SKILL.md`), klik daarna op de Skills-pagina bij `pa` op **Meer opties (drie puntjes) -> Skill vervangen (Replace skill)** en upload daar de volledige map **`pa`**.
4. Voeg je persoonlijke contextbestanden vanuit Google Drive toe aan de skill:
   - Open de skill `pa` in bewerkmodus en klik onder de instructies op **Bestanden toevoegen -> Google Drive**.
   - Selecteer `focus.md`, `profiel.md`, `act-profile.md` (en optioneel `rolbeschrijving.md` en je huidige maandlogboek).
5. Sla de skill op en controleer op het Skills-overzicht dat de schakelaar bij **`pa`** op **Actief (Aan)** staat.

---

## Stap 5: Controle & Eerste Test (Web en Mobiel)

1. Open een nieuwe chat op `gemini.google.com` of in de **Gemini app op je telefoon**.
2. Typ **`@pa`** in het tekstveld en selecteer de skill `pa` uit de keuzelijst.
3. Verstuur alleen `@pa`:
   - Controleer of `@pa` direct jouw actuele doelen, Vermijden-lijst en open acties uit `focus.md` van Google Drive toont en vraagt waar je mee aan de slag wilt.
4. Test de Write Gate + Drive CRUD:
   - Typ bijvoorbeeld: `@pa logboek korte test om de Google Drive-koppeling te verifiëren`.
   - Controleer dat `@pa` **eerst stopt**, het exacte Markdown-blok toont en vraagt: *"Akkoord met deze mutatie(s) op Google Drive? (ja/nee)"*, en pas na jouw `ja` het bestand op Drive bijwerkt.

---

## Overzicht van dagelijkse `@pa`-aanroepen

| Wat je typt in de Gemini app | Wat `@pa` doet |
| :--- | :--- |
| `@pa` | Toont je actuele Focus-dashboard vanuit Google Drive en de beschikbare keuzes. |
| `@pa dagstart` | Start direct Stap 1 van 4 van de dagvoorbereiding en O-S-A priming. |
| `@pa alleen O-S-A` | Slaat stap 1 en 2 over en primet direct je risico-overleggen van vandaag. |
| `@pa reframe [situatie]` | Start het 8-stappen Socratische herkaderingsproces. |
| `@pa feedback voor [collega of retro]` | Formuleert via 6 stappen een boodschap van maximaal 5 zinnen (*Ruimte Teruggeven*). |
| `@pa doel [idee of doel]` | Vormt of verscherpt een SMART/OKR-doel inclusief drijfverencheck. |
| `@pa prioriteren` | Past het 5/25-filter toe en werkt je Focus- en Vermijden-secties bij. |
| `@pa roadmap` | Zet je doelen en mijlpalen in 2-4 thema's op een kwartaaltijdlijn. |
| `@pa logboek [update of reflectie]` | Stelt een voortgangs- of reflectie-entry op en schrijft na akkoord naar je logboek. |
| `@pa review` | Voert een periodieke review uit met 3-delig stagnatierapport en optionele gap-analyse. |
| `@pa energietrend` | Berekent je reeksen (streaks) en energiescore-ontwikkeling uit je logboeken. |
| `@pa spar met me over [onderwerp]` | Start alleen-lezen sparring met ACT-, DISC- en drijfverenspiegeling. |
| `@pa verbeter de skill: [punt]` | Voert een Skill-Retro uit en levert een verbetervoorstel voor een van de skill-bestanden. |

---

## Basistemplates voor een schone start op Google Drive

Gebruik onderstaande templates als je nieuwe bestanden op Google Drive wilt klaarzetten.

### 1. Template `focus.md`

```markdown
# PA Stuurpaneel — Focus & Operatie

## 1. STRATEGIE & DOELEN

### Persoonlijk
- **[Doelnaam]**: [SMART/OKR resultaat en einddatum]

### Werkgever
- **[Doelnaam]**: [SMART/OKR resultaat en einddatum — zie eventueel `doelen/<doel-titel>.md`]

---

## 2. BESLISREGELS & 5/25 FILTER

### Actieve Focus — Persoonlijk
- **[Kernfocus]**: [Korte afbakening]

### Actieve Focus — Werkgever
- **[Kernfocus 1]**: [Korte afbakening]
- **[Kernfocus 2]**: [Korte afbakening]

### Vermijden (Afleiding — Verboden Terrein)
- **[Geparkeerd item]**: [Concrete focus-kost als je hier toch op instapt]

---

## 3. RODE VLAGGEN & ANKERS

- **[Rode vlag / Trigger]**: [Concreet pauze-anker of gewenst gedrag]

---

## 4. DAY-TO-DAY FOCUS

- [Hoofdprioriteit voor de lopende week]

---

## 5. VOLGENDE ACTIES & TAKENOVERZICHT

**[Open]**
- [ ] [Concrete eerstvolgende actie]

**[Afgerond]**
- [x] [Voorbeeld afgeronde actie] (afgerond: YYYY-MM-DD)

---

## 6. DOORLOPENDE ROUTINES

- [Vaste dag- of weekroutine]
```

### 2. Template `profiel.md`

```markdown
# Persoonlijk Profiel & Drijfveren

## Rol & Context
- **Functie:** [Functietitel en teamcontext]
- **Kernverantwoordelijkheid:** [Waar je primair op stuurt]

## Intrinsieke Drijfveren
- **[Drijfveer 1]:** [Wat jou natuurlijk energie en eigenaarschap geeft]
- **[Drijfveer 2]:** [Wat jou natuurlijk energie en eigenaarschap geeft]
- **Energielekken:** [Wat structureel energie kost of haaks staat op je drijfveren]

## Ontwikkelplan
- **Korte termijn (1-3 maanden):** [Focuspunt]
- **Middellange termijn (3-12 maanden):** [Focuspunt]
- **Lange termijn (> 1 jaar):** [Focuspunt]
```

### 3. Template `act-profile.md`

```markdown
# Psychometrisch Profiel (ACT & DISC)

## Primaire Kwaliteiten
- **Communicatie & Strategie:** Sterk in het structureren van complexe vraagstukken naar heldere kaders en verhaallijnen.

## Aandachtspunten & Spiegels
- **Ratio-voorkeur:** Neiging om emoties en spanning cognitief te analyseren of weg te redeneren; aandacht voor fysieke signalen en gevoel.
- **Actie vs. Aanpassingsvermogen (`Ik: 2 / Ander: 0`):** Sterke stuur- en oplossingsreflex (`Sturend`, `Initiatiefrijk`). Aandachtspunt: bewust vertragen, open vragen stellen en ruimte laten in plaats van overnemen of voorschrijven.
- **Woorden-pauzeanker:** Bij onverwachte wrijving een bewuste pauzezin inzetten in plaats van mentaal uitchecken.
```

### 4. Template `logboek/YYYY-MM-logboek.md`

```markdown
# Maandlogboek — [YYYY-MM]

## [YYYY-MM-DD] — Start Maandlogboek

- **De Kern:** Startpunt van het maandlogboek op Google Drive.
- **Energie & Focus Score:** 8/10
- **Reflectie & Voortgang:**
  - Google Drive Workspace ingericht en gekoppeld aan `@pa`.
- **Knelpunten & Patronen:**
  - Geen.
- **Volgende Stappen:**
  - [ ] Eerste dagstart uitvoeren via `@pa dagstart`
- **Gekoppelde Doelen:** Algemeen
```
