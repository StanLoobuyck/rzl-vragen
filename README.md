# RZL vragenbank

De vragen van het [RZL Oefenplatform](https://github.com/StanLoobuyck/rzl-oefenplatform), één JSON-bestand per hoofdstuk.
De app haalt deze map live op: wat hier op `main` staat, verschijnt binnen een paar minuten bij iedereen in de app. De app hoeft niet opnieuw gepubliceerd te worden.

## Een hoofdstuk toevoegen of verbeteren

1. Controleer het bestand eerst: sleep het in de app via **Importeren**. De app toont elke fout per vraag.
2. Zet het in `chapters/`, met als naam `hoofdstuk-NN-onderwerp.json` (bv. via **Add file → Upload files** op GitHub).
3. Commit op `main`. Een GitHub Action werkt `chapters/index.json` automatisch bij.

Regels:
- Eén bestand per hoofdstuk, met `chapter.id` `h01` tot `h10` (zie de lijst hieronder).
- Verander nooit het `id` van een bestaande vraag: ieders voortgang hangt eraan vast. Nieuwe vragen krijgen het volgende nummer.
- Een bestand met fouten breekt de app niet: het wordt overgeslagen.

Formaat: [BESTANDSFORMAAT.md](https://github.com/StanLoobuyck/rzl-oefenplatform/blob/main/docs/BESTANDSFORMAAT.md) in de app-repo.

| id | Hoofdstuk |
|---|---|
| h01 | Verantwoordelijkheid |
| h02 | Gedragscodes en normen |
| h03 | Ethische theorieën (1) |
| h04 | Ethische theorieën (2) |
| h05 | De ethische cyclus |
| h06 | Deugdethiek |
| h07 | Deugdethiek (3) |
| h08 | Godsgeloof |
| h09 | Matigheid, milieu en schepping |
| h10 | Verstandigheid, nederigheid en liefde |
