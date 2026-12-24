# Overstappen op de originele code van Aapjedotinfo

Stand: 24 december 2026. Uitgangspunt: ESP32 met `esphome/aurea-wp.yaml` uit deze repo (commit `a09c4e9`),
AVR-brug v1, modus stooklijn, koppeling aan. Doel: hun `main` (commit `c19662c`, 17-12-2026) ongewijzigd.

## 1. Conclusie

Het kan. Van onze aanpassingen is er nog één nodig voor het huidige gebruik: **de stooklijn die alleen stookt
als de Adam warmte vraagt**. Die zit in een klein eigen bestand,
[`esphome/aurea-wp-upstream.yaml`](../esphome/aurea-wp-upstream.yaml), dat hun hele yaml als pakket inlaadt.
Hun bestanden worden niet gekopieerd of gewijzigd; een nieuwe versie is een andere `ref:`.

## 2. Onze aanpassingen naast hun code

| Onze aanpassing | Bij hen | Nodig? |
|---|---|---|
| `91 91` / bevroren temperaturen | Opgelost aan de bron (`76d2d1d`): echo van het eigen telegram bij stand 7 | nee |
| Stand vasthouden bij ontbrekend ID2, uit na 15 min | Zit er niet in | nee, de bekende oorzaak is weg |
| Bijspring-fix (CV-vlag, 8 K marge) | In `main` | nee |
| Haakjes rond `${thermo_ok}` (brug v1) | **Nog niet opgelost**; raakt modus `auto` | in ons bestand, via `substitutions` |
| Stooklijn volgt warmtevraag Adam | **Zit er niet in** | ja, in ons bestand |
| Omschakelen naar ketel bij kou | Zit er niet in | in ons bestand, standaard uit |
| RX-tellers, "Temperatuurdata leeftijd", hex-sensoren | Zit er niet in | nee, waren voor het zoeken |

### Waarom hun modus `kamertemperatuur` geen vervanging is

Met *Kamerinvloed* 0 geeft die modus precies de stooklijn, met aan/uit op de kamer. Maar hij kijkt alleen naar
de ene kamer die de Adam via OpenTherm meldt. Op 10-11-2026 meldde de Adam kamer 19,3 bij gewenst 19,0 en vroeg
tegelijk 35 °C water: een andere zone had warmte nodig. Deze modus zou dan uitschakelen.

### Wat er nieuw bij komt

| Instelling | Standaard | Advies bij de overstap |
|---|---|---|
| Na ontdooien niet opschakelen | **10 min** | eerst **0**: dat is het huidige gedrag. Later 10 proberen tegen het doorschieten |
| Noodrem aanvoer | 58 °C | laten staan |
| Stooklijn bij 0 en +10 °C | 0 (niet gebruikt) | laten staan; handig om de lijn rond 0 °C op te tillen |
| Basisstand bij +10 / 0 / −10 °C | 0 (uit) | laten staan |
| Dode zone aanvoer, Remgrens vooruitkijken | 0,3 / 1,0 | laten staan, gelijk aan nu |

## 3. Stappenplan

**Vooraf**

1. Kies een moment dat het niet vriest en je thuis bent. De warmtepomp staat ±5 min stil.
2. Maak een screenshot van alle groepen op `http://aurea-wp.local`. De instellingen horen bewaard te blijven
   (zelfde apparaat en namen), maar dat is niet getest.
3. Bewaar de huidige yaml uit de Device Builder als `aurea-wp-oud.yaml` op je computer. Dat is de terugweg.
4. ESPHome Device Builder moet minimaal 2026.10.0 zijn.

**Overstappen**

5. Device Builder → `aurea-wp` → **EDIT** → alles vervangen door `esphome/aurea-wp-upstream.yaml` → **SAVE**.
   De Secrets blijven zoals ze zijn. Er hoeven geen andere bestanden bij.
6. **INSTALL → Wirelessly**.
7. Zet meteen *Na ontdooien niet opschakelen* op **0** en vergelijk de rest met je screenshots. Let op *Modus*
   (stooklijn), beide stooklijnpunten, *Maximale stand*, *Stap-interval* en *Thermostaat stuurt warmtepomp* (aan).
8. *Stooklijn volgt warmtevraag thermostaat* staat standaard aan. Controleer dat.

**Controleren**

9. Na 2 min, terwijl de Adam warmte vraagt: *Regeling* = "stooklijn", *Bijstookreden* = "warmtepomp redt het …".
10. Zet de Adam omlaag tot er geen vraag is: binnen ±10 s gaat *Systeem* uit en *Stand* naar 0. Zet hem terug:
    binnen ±40 s gaat *Systeem* weer aan.
11. **Stand 7**: laat hem een paar minuten op stand 7 draaien (of modus handmatig, stand 7). *Aanvoer* en *Retour*
    moeten blijven bewegen. Dit is de test of hun fix bij jou werkt.
12. Exporteer na de eerste nacht met vorst en defrosts de geschiedenis en vergelijk met `ANALYSE_WINTER_2026.md`.

**Terug**: plak `aurea-wp-oud.yaml` terug → **INSTALL**. Daarmee is alles zoals het was.

**Opruimen** (als het een week goed gaat): de oude diagnose-entiteiten in HA staan op "niet beschikbaar" en kun je
verwijderen. `esphome/aurea-wp.yaml` en `esphome/components/chofu_wp` kunnen dan uit deze repo.

## 4. Aandachtspunten

- *Systeem* gaat nu vanzelf aan en uit met de warmtevraag. Zet je hem **met de hand** uit, dan blijft hij uit.
- *Omschakelen naar ketel bij kou*: zet *Bijstook pas onder buitentemperatuur* minstens 1 °C hoger dan *Alleen
  ketel onder buitentemperatuur*. Hun koppeling geeft de ketel alleen onder die bijstookgrens vrij; staat die
  lager, dan schakelt hij pas daar om, en zonder hysterese. Dit is niet op hardware getest.
- Bijwerken: beide `ref:`-regels naar een nieuwere commit van hen zetten. Lees eerst hun commits; een nieuwe
  standaardwaarde (zoals de ontdooipauze) verandert anders ongemerkt het gedrag.
- Beter dan een eigen bestand: "stooklijn volgt warmtevraag" en de haakjes als issue of pull request bij hen
  aanbieden. Dan draait straks alles op hun code.

## 5. Getest

- Regelprotocol nagebootst met echo op de lijn: hun code ontvangt bij elke stand 0–10 alle ID2-frames; de versie
  van 23-11 ontving er bij stand 7 geen enkele.
- `esphome/aurea-wp-upstream.yaml`: zie §6 voor de build. Niet op de warmtepomp getest.

## 6. Build

ESPHome 2026.10.2, met test-secrets, alles opgehaald van hun GitHub (`c19662c`): build geslaagd (flash 54 %, RAM 36 %).
