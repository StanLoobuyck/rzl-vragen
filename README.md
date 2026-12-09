# RZL vragenbank

De vragen van het [RZL Oefenplatform](https://github.com/StanLoobuyck/rzl-oefenplatform), één JSON-bestand per hoofdstuk.
De app haalt deze map live op: wat hier op `main` staat, verschijnt binnen een paar minuten bij iedereen in de app. De app hoeft niet opnieuw gepubliceerd te worden.

## Een hoofdstuk toevoegen of verbeteren

1. Controleer het bestand eerst: sleep het in de app via **Importeren**. De app toont elke fout per vraag.
2. Zet het in `chapters/`, met als naam `les-NN-onderwerp.json` (bv. via **Add file → Upload files** op GitHub).
3. Commit op `main`. Een GitHub Action werkt `chapters/index.json` automatisch bij.

Regels:
- Eén bestand per les, met `chapter.id` `les01` tot `les09` en `chapter.number` 1 tot 9 (zie de lijst hieronder).
- Verander nooit het `id` van een bestaande vraag: ieders voortgang hangt eraan vast. Nieuwe vragen krijgen het volgende nummer.
- Een bestand met fouten breekt de app niet: het wordt overgeslagen.

Formaat: [BESTANDSFORMAAT.md](https://github.com/StanLoobuyck/rzl-oefenplatform/blob/main/docs/BESTANDSFORMAAT.md) in de app-repo.

| id | Les |
|---|---|
| les01 | Les 1 - Verantwoordelijkheid |
| les02 | Les 2 - Gedragscodes |
| les03 | Les 3 - Ethische theorieën (1) |
| les04 | Les 4 - Ethische theorieën (2) |
| les05 | Les 5 - Ethische cyclus + Deugdethiek (tags "ethische cyclus" en "deugdethiek") |
| les06 | Les 6 - Kardinale en theologale deugden |
| les07 | Les 7 - Godsgeloof |
| les08 | Les 8 - Matigheid, milieu en schepping |
| les09 | Les 9 - Verstandigheid, nederigheid en liefde |

De lijst `lessons` in `chapters/index.json` bepaalt welke lessen de app toont (ook zonder vragen). De GitHub Action laat die lijst staan.
