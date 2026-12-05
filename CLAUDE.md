# Bodega Smoke Test: Übergabe für Claude Code

## Wer und wofür
Laurin (Masterstudent Wirtschaftsingenieurwesen, TU Wien) baut mit Jonas und Samuel das ESI-Innovationsprojekt BlackBox (TU Wien i²c, 2026/27). Die Marke des Lebensmittelkonzepts heißt Bodega. Diese Seite ist ein Smoke Test: Besucher bestellen scheinbar einen Wocheneinkauf aus Billa, Spar oder Hofer und holen ihn an einer Abholstation ab. Am Ende erfahren sie, dass Bodega noch nicht verfügbar ist, und können sich mit E-Mail anmelden. Gemessen wird, wie weit Besucher kommen und was sie wählen. Es wird nichts verkauft.

## Arbeitsregeln
- Mit Laurin auf Deutsch kommunizieren, kompakt und übersichtlich.
- Keine Gedankenstriche, Pfeile oder Emojis in Texten der Seite und in Dokumenten.
- Auffällige Unstimmigkeiten klar und ausdrücklich melden, nicht nur nebenbei.
- Annahmen kritisch hinterfragen und Schwächen benennen.
- Die Seite soll echt wirken. Kein Prototyp-Hinweis im Kopf oder auf der Startseite. Der Satz "nicht mit Billa, Spar oder Hofer verbunden" steht auf der Startseite unten und im Impressum und bleibt.
- Aktionsware, Tiefkühl, Fertiggerichte, Theke, Alkohol und Nischenprodukte sind nicht im Katalog. Es gelten reguläre Preise.

## Dateien
- `index.html`: gesamte Seite, ein Skript, kein Build. Katalog wird per `fetch('catalog.json')` geladen.
- `catalog.json`: Zeilen `[Kategorie, Gruppe, Kette, Typ g|b|m, Produkt, Menge, Preis, Grundpreis, det]`. `det`: `t` Detailtext, `o` Herkunft, `a` aus Österreich, `b` Bio, `k` Klasse I, `i` Bild-ID. Typ g gleich günstigste Variante, b Bio, m Marke.
- `impressum.html`, `datenschutz.html`: enthalten Platzhalter in eckigen Klammern (Name, Anschrift, E-Mail).
- Hosting: GitHub Pages, Repo `lmeusburger78-ai/bodega-analytics`, Branch `main`, Root. Adresse: https://lmeusburger78-ai.github.io/bodega-analytics/

## Ablauf der Seite (Schritte 0 bis 9)
Start, 3 Fragen, Kette (Billa, Spar, Hofer), Produkte (Kacheln mit Bild, Filter Aus Österreich, Bio, Klasse I), Warenkorb (Mindestbestellwert 25 EUR), Zustellung (Abholstation kostenlos, Hauszustellung +6,50 EUR nur für Billa und nur in Wien), Station und 20-Minuten-Zeitfenster, Schlussseite mit E-Mail-Anmeldung und Weitersagen.

## Stationen
Wien (Haltestellen nach Bezirk, dazu Uni-, Büro- und Spital-Standorte wie Kaisermühlen VIC, AKH, Schottentor, WU, Erdberg, Aspern Seestadt, Hauptbahnhof, Westbahnhof), Innsbruck (Hauptbahnhof, Marktplatz, Universität, Olympiaworld, Congress) und Vorarlberg (Bregenz, Wolfurt, Dornbirn, Hard, Höchst, Nenzing, bei Schichtbetrieben). Jede Station hat einen Typ (verkehr, uni, buero, sport, schicht). Schicht-Stationen haben Abholzeiten von 05:00 bis 22:40, alle anderen 08:00 bis 19:20. Stationen sind Platzhalter. Keine Firmennamen bei Stationen, das würde eine Kooperation vortäuschen.
Später geplant: Graz, Linz, Salzburg, Park- und Kurzhaltemöglichkeit pro Station (Auto, vor allem ländlich), Veranstaltungsorte, Frage zur Anreiseart.

## Tracking (Google Analytics 4, mit Cookie-Banner)
- Mess-ID in `GA_ID` oben im Skript eintragen (aktuell Platzhalter `G-XXXXXXXXXX`, dann wird nichts geladen).
- Banner mit gleichwertigem Akzeptieren und Ablehnen. GA wird erst nach Zustimmung geladen. Entscheidung in `localStorage` (`bodega_cc`). Link "Cookie-Einstellungen" im Fuß.
- Ereignisse über `track(name, params, once)`: `schritt_N_name` je Schritt, `frage_beantwortet`, `kette_gewaehlt`, `produkt_details`, `suche_genutzt`, `in_den_warenkorb`, `erster_artikel`, `mindestwert_erreicht`, `warenkorb_weiter`, `zustellung_gewaehlt`, `region_gewaehlt`, `station_gewaehlt` (mit region und standorttyp), `zeitfenster_gewaehlt`, `bestellung_abgeschickt`, `email_angemeldet`, `email_abgelehnt`, `weitersagen_klick`.
- Kennzahlen des Teams: Awareness (Besucher, Herkunft über UTM), Evaluation (Fragen, Kette, Verweildauer), Interaction (Warenkorb, Lieferart, Station), Retention (Anmeldung, Rückkehrer), Referral (Weitersagen mit `utm_source=share`).
- UTM-Links je Kanal verteilen, z. B. `?utm_source=instagram`, `?utm_source=whatsapp`, `?utm_source=uni`.
- In GA4 die Aufbewahrung der Ereignisdaten auf 14 Monate stellen, Google-Signale aus, erweiterte Messung aus.

## Offene Punkte (Stand 5.12.2026)
1. Mess-ID von GA4 eintragen.
2. Impressum und Datenschutz: Name, Anschrift (Institutsadresse nur nach Freigabe), E-Mail eintragen.
3. E-Mail-Speicherung: Aktuell werden Anmeldungen nirgends gespeichert, nur als GA-Ereignis gezählt. Geplant ist ein Google Formular als Speicher (vorausgefüllter Link von Laurin, Seite schickt im Hintergrund per `fetch` mit `no-cors`). Datenschutzerklärung dann um Google Formulare ergänzen.
4. 49 Produkte ohne Mengenangabe prüfen (lose Ware bei Spar wie Karotten, Sellerie, Kren lose, Ananas, Süßkartoffel, Spaghetti-Kürbis, Jungzwiebel, Kräuter im Topf; Hofer Schweinesteaks, Gulaschfleisch, Lachsfilet; etwa 30 Gewürze). Nur auf den Produktseiten prüfen, nicht raten.
5. Billa-Eigenmarken (Clever, BILLA, BILLA Bio, Ja! Natürlich) ergänzen, wo sie fehlen. Preise nochmals gegenprüfen.
6. Google Fonts besser selbst hosten (Datenschutz).
7. Nährwerte fehlen bei etwa 410 Spar- und 160 Billa-Produkten, Hofer ohne Herkunft, Zutaten, Nährwerte.

## Katalog neu erzeugen: Hinweise
- Spar: Suche ist clientseitig gerendert, nur über Browser mit Pausen abfragbar (Limit nach etwa 70 bis 130 Abfragen, Seitenaufrufe alle 10 Abfragen neu starten). Die interne API von Spar nicht direkt aufrufen.
- Billa: shop.billa.at liefert Daten in `script#__NUXT_DATA__`, Preise in Cent.
- Hofer: Suche unter `/produkte/suche?q=...`. Produkte mit "Verfügbar seit" sind Aktionsware und werden ausgeschlossen. Die API von Hofer nicht direkt aufrufen.
- Katalog hat derzeit rund 455 Gruppen bei Spar, 448 bei Billa, 105 bei Hofer.
