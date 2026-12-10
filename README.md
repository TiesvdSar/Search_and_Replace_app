# Search and Replace app

Een desktoptool voor Windows om veel termen tegelijk te vervangen in bestanden en mappen, op basis van een CSV-bestand met oude en nieuwe waarden. Ik heb hem gemaakt voor mijn dagelijkse werk, omdat ik geen bestaande tool kon vinden die dit deed én door IT werd goedgekeurd.

## Wat de tool doet

- Vervangt in één keer alle termen uit een CSV-mapping (kolommen `oud,nieuw`).
- Werkt op losse bestanden of op hele mappen, desgewenst inclusief submappen.
- Laat vooraf een voorbeeld van de mapping zien en houdt een log bij van wat er gewijzigd is.
- Maakt standaard een back-up van elk gewijzigd bestand (`bestand.txt.bak`).
- Opties: hoofdlettergevoelig zoeken en alleen hele woorden vervangen.
- Ondersteunt tekstbestanden zoals `.txt`, `.csv`, `.json`, `.xml`, `.html`, `.md`, `.yaml`, `.ini`, `.py`, `.js` en meer.

## Installeren en starten

1. Installeer [Python 3](https://www.python.org/downloads/) (vink "Add Python to PATH" aan). Tkinter zit standaard bij Python; er zijn geen extra packages nodig.
2. Download of clone deze repo.
3. Dubbelklik op `Starten.bat`, of start vanaf de commandline:

   ```
   python search_and_replace.py
   ```

## Gebruik

1. Kies de bestanden of de map die je wilt aanpassen.
2. Kies een CSV-bestand met je vervangingen, bijvoorbeeld:

   ```
   oud,nieuw
   hallo,hello
   wereld,world
   ```

   Zie `voorbeeld_mapping.csv`. Met `test_bestand.txt` en `test_mapping.csv` kun je het veilig uitproberen.
3. Zet de gewenste opties aan of uit en start het vervangen.

## Gebouwd met

Python en Tkinter.
