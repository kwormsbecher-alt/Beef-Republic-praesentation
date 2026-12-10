# Beef Republic – Präsentationsentwürfe

Drei Design-Varianten für die neue Website des Restaurants Beef Republic.
**Nur Entwurf:** Alle Kontaktdaten, Adressen, Gerichte und Preise sind Beispieldaten.
Die Seiten sind für Suchmaschinen gesperrt (`noindex`).

## Dateien

- `index.html` – Auswahlseite mit Links zu den drei Varianten
- `variante-a.html` – „Prime“ (edel, Gold)
- `variante-b.html` – „Feuer“ (rustikal, Markenrot)
- `variante-c.html` – „Hearth“ (ruhig, elegant)
- `admin.html` – Admin-Bereich als DEMO (Tischplan, Anfragen, Speisekarte, Öffnungszeiten – alles simuliert)
- `karte/speisekarte.pdf` – Beispiel-Speisekarte (wird später im Admin-Bereich ausgetauscht)

Jede Variante ist **eine einzige Datei**: Aufbau, Gestaltung und Technik, Schriften lokal eingebettet (kein Google Fonts).

## Wo was steht (Suchbegriffe in jeder Variante)

| Was | Suchbegriff |
|---|---|
| Farben (dunkel + hell) | `FARBEN` |
| Öffnungszeiten (steuern auch die Reservierungs-Uhrzeiten) | `OEFFNUNGSZEITEN` |
| Letzte Reservierung vor Schluss | `LETZTE_RESERVIERUNG_VOR_SCHLUSS` |
| Reservierungsformular | `RESERVIERUNG` |
| Reservierungs-Popup | `RESERVIERUNGS-POPUP` |
| Schwebender Burger-Knopf („Hunger? Jetzt reservieren“) | `res-schwebend` |
| Speisekarte | `SPEISEKARTE` |
| Logo (Variante B: eingebettet, später als Datei) | `LOGO` |
| Titelschrift (Variante B) | `TITELSCHRIFT` |
| Design-Panel (Präsentation: Variante, Schriften, Farbe, Hell/Dunkel) | `DESIGN-PANEL` |
| Öffnungs-Status („Wir öffnen in 10 Min.“ usw.) | `BALD_MINUTEN` |
| Personen mit Minus/Plus | `MAX_PERSONEN` |
| Kinderstühle (+1 Platz) und Hinweis für große Gruppen | `GROSSE_GRUPPE_AB` |
| Foto-Platzhalter | `class="bild` |
| Gelbe Fragezettel | `class="ph"` |

## Vor dem Livegang

- [ ] Eine Variante auswählen, die anderen löschen
- [ ] Alle gelben Fragezettel beantworten und entfernen
- [ ] Beispieldaten (Musterstadt, 0123 4567890, info@example.com) ersetzen
- [ ] Logo und Fotos einsetzen
- [ ] Reservierung an PHP-Datei anbinden (Mail an Restaurant + Eingangsbestätigung)
- [ ] Design-Panel entfernen und nur die benutzten Schriften eingebettet lassen (spart ca. 700 KB)
- [ ] `noindex`-Zeile und den Präsentations-Knopf („Fragen ausblenden“, „Alle Varianten“) entfernen

## Lizenzen

Symbole: [Lucide](https://lucide.dev) (ISC). Schriften: Bebas Neue, Work Sans, Playfair Display, Jost, Cormorant Garamond, Kaushan Script, Rubik Dirt (alle SIL Open Font License).
