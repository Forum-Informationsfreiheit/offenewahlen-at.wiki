* [GESIS FDZ Wahlen](http://www.gesis.org/das-institut/kompetenzzentren/fdz-wahlen/)
* [http://asv.informatik.uni-leipzig.de/download/sentiws.html](http://asv.informatik.uni-leipzig.de/download/sentiws.html)
* [European Social Survey](http://www.europeansocialsurvey.org/)
    * [Austria](http://www.europeansocialsurvey.org/data/country.html?c=austria)
    * [Politics](http://www.europeansocialsurvey.org/data/themes.html?t=politics)

## Datenquellen

* Landtags- und auch Gemeindratswahlen pro Bundesland: 
    * Burgenland: [https://apps.bgld.gv.at/web/egov.nsf/xpWahlen.xsp](https://apps.bgld.gv.at/web/egov.nsf/xpWahlen.xsp)
    * Kärnten: [http://www.ktn.gv.at/39862_DE-LAND_UND_POLITIK-Wahlen](http://www.ktn.gv.at/39862_DE-LAND_UND_POLITIK-Wahlen)
    * Niederösterreich: [http://www.noe.gv.at/Politik-Verwaltung/Wahlen.html](http://www.noe.gv.at/Politik-Verwaltung/Wahlen.html)
    * Oberösterreich: [http://www.land-oberoesterreich.gv.at/12754.htm](http://www.land-oberoesterreich.gv.at/12754.htm) 
    * Salzburg: [https://www.salzburg.gv.at/pol/ls-wahl/](https://www.salzburg.gv.at/pol/ls-wahl/)
    * Steiermark: [http://www.verwaltung.steiermark.at/cms/beitrag/11679987/74837604/](http://www.verwaltung.steiermark.at/cms/beitrag/11679987/74837604/) 
    * Tirol: [https://wahlen.tirol.gv.at/](https://wahlen.tirol.gv.at/)
    * Vorarlberg: [http://www.vorarlberg.at/wahlen](http://www.vorarlberg.at/wahlen)
    * Wien: [https://www.wien.gv.at/politik/wahlen/index.html](https://www.wien.gv.at/politik/wahlen/index.html)

Die Daten in AT liegen überwiegend in xls und/oder csv vor, die Struktur ist sehr unterschiedlich, angefangen vom Aufbau bis hin zu den vorhandenen Daten

Die erfassten Stimmen werden von der niedrigsten bis zur höchsten Wahlbehörde gemeldet: Sprengel → Gemeinde → Bezirk → Landes → Bundes

Die Ergebnisse auf Sprengelebene werden nicht dokumentiert, sondern nur weitergemeldet.

Das BMI stellt dann die Daten auf einen FTP oder push ihn via FTP auf Wunschort in Form eines Spreadsheet für die APA und den ORF. Die APA bereitet die Daten dann für weitere Medienhäuser auf (XML?). Alle haben mit den selben schlechten Daten zu kämpfen. Die Probleme treten in verschiedenen Medienhäusern in verschiedener Form auf, auch immer wieder.

Landtagswahlen: Die Zeitungen bekommen hier direkten Zugang bei der Landeswahlbehörden auf die orginal Daten (Zumindest in der Steiermark so)

## Prinzipien
* zeitlich: so schnell wie möglich wie sie nützlich vorhanden sind. Da die Prozessabschnitte der Wahlen interdependent sind und aufeinander aufbauen, ist dies ein sehr wichtiger Punkt. Dabei müssen Daten regelmäßig aktualisiert werden, weshalb Nutzer_innen schnell die Änderungen auffinden und identifizieren sollen können. Daten gleich zu veröffentlichen zeigt, dass der Prozess vertrauenswürdig ist. Beispiel Ergebnisse Wahllokal: Wenn es zu veränderungen kommt, müssen a) die Daten explizit die Änderung beinhalten, b) warum die Änderungen gemacht wurden und c) wann diese gemacht wurden. 
* granular: kleinste möglichke Granularität und Detail. Nicht aggregiert oder verändert. Rohdaten! Wichtig für Transparenz und Rechenschaft. Wichtig um Betrug und Fehler zu finden. Leaders of the G8 governments explicitly acknowledged the importance of this principle when they signed the[ G8 Open Data Charter (and Technical Annex)](https://www.gov.uk/government/publications/open-data-charter/g8-open-data-charter-and-technical-annex#principle-2-quality-and-quantity) in June of 2013. In the Open Data Charter, the governments of Canada, France, Germany, Italy, Japan, Russia, the United States and the United Kingdom commit to releasing high-quality open data and state that the data will be "in their original, unmodified form and **at the finest level of granularity available**."
* Frei im Internet zugänglich: keine monetären Kosten. Leicht auffindbar. SEO, Sitemap. 
* komplett und als ganzes: Ist besonders wichtig, wenn es einen geographischen Faktor zu den Wahlen gibt. Die Daten sollen in einer Datei zugänglich sein. Komplett bedeutet auch, dass es eine umfassende Dokumentation zu den Daten gibt. Mind. Inhalt: Struktur der Daten, Felder, Abkürzungen, Variablen, wie die Daten gesammelt, zweck der Sammlung, Zielgruppe, Links zu weiterführenden Daten, Kontakt bei Fragen und Labels. → G8 Open Data Charter: "Vollständig beschrieben um Nutzer_innen die Daten vollständig zu verstehen."
* analysierbar: maschinenlesbar. Daten, die einfach von Computerprogrammen extrahiert werden können. Beispiel für Unterschied zwischen human und machine readable: Cover eines Magazins und Barcode dazu. Keine PDF’s (nur ergänzend)
* Nicht proprietär: Open Definition. Proprietär ist nicht auf Langfristigkeit ausgelegt. → CSV, JSON, XML
* Nicht diskriminierend: keine Barrieren in der Nutzung. Keine Anfordungen an Nutzungszweck, keine Registrierung oder Ähnliches. Anonymer Zugang zu Daten! 
* Freie Lizenzierung: nutzen, aufbauen und teilen für jeden Zweck. Open Definition. Public Domain zu bevorzugen (in AT explizite Public Domain Dedication machen!). Best Practice: Argentinien
* Permanent zugänglich: unendlich lange. Stabiler Service. zB Archiv oder Repository. Permantente URL verwenden. 

## Schlüssel-Kategorien
Sind wichtig um die Integrität der Wahlen sicher zu stellen. Die Kategorien starten bei den Vorwahlen, gehen durch den Wahltag und bewegen sich in die Nachwahl-Periode. Dabei soll eine Definition der Abschnitte und eine Erklärung wie sich diese zu den Integritäts-Prinzipien beziehen.

* Rechtliches Rahmenwerk: Wahlrecht und andere legislative Texte die sich auf Wahlen beziehen inklusive Texte von der Wahlbehörde.
* Wahlgrenzen (Distrikte): 
* Wahlbehörden und Administration: sollen unabhängig sein. Informationen über die Wahlbehörden sind für die Vertrauensbildung sehr wichtig, zB Infos zu Angestellten und Beisitzer_innen.  
* Wahlbehörden-Prozesse: Infos über die Prozesse der Wahlbehörden um Entscheidungen zu den Wahlen nachvollziehen zu können.
* Sicherheit: nicht relevant
* Parteien-Registrierung: nicht wirklich relevant
* Wahl Qualifikationen: nicht wirklich relevant
* Wahlkampagnen: Zeitfenster der Kampagne
* Kampagnenfinanzierung: alle Einnahmen und Ausgaben um Kandidat_innen und/oder Partei zu bewerben. 
    * Einnahmen: Öffentlich und Privat. Manchmal Limits: Obergrenze Ausgaben, Untergrenze Meldung. Prozesse zur Kontrolle der Einhaltung der Regeln gehört auch dazu. Direkt (Geld) und indirekt (Zugang zu Services wie Medien, Staatseigentum, Drucksorten.
    * Ausgaben: Inflationär angepasste Werte. 
* Wahlregistrierung
* Wahllisten
* Wahl Bildung
* Wahllokale
* Wahlergebnisse
* Elektronisches Wählen und Zählen: nicht relevant
* Wahlbeschwerden, Wahlanfechtung und Aulfösung

## Open Data

### Status Quo

Von insgesamt 110 Ergebnissen beim [Suchbegriff "wahl"](https://www.data.gv.at/suche/?search-term=wahl&connection=and&search-data-only=search-data-only#showresults) (5. Juli 2016), sind lediglich folgende 6 Datensets zu Wahlen vollständig.

* Buneswahlen (BMI)
    * EU Wahl [2014](https://www.data.gv.at/katalog/dataset/2b10a91b-51d5-4e34-b992-8fd3a3121f0d) → nicht auf Sprengelebene, nicht UTF8
    * [NRW13](https://www.data.gv.at/katalog/dataset/09716341-2bea-4298-9525-e936d8247d19)
* Land Niederösterreich
    * LTW 
        * [2008](https://www.data.gv.at/katalog/dataset/ad0033dd-231e-440f-936f-1d6eecc50018): Latin1, schlechter Header, nicht auf Sprengelebene
        * [2003](https://www.data.gv.at/katalog/dataset/c4ca1ffc-e8f1-4ce9-8acc-35a2f667b75b): Latin1, schlechter Header, nicht auf Sprengelebene
        * [2013](https://www.data.gv.at/katalog/dataset/cc80fb78-6ede-4032-bed3-663c11629894): Latin1, schlechter Header, nicht auf Sprengelebene
        * [1998](https://www.data.gv.at/katalog/dataset/land-noe-landtagswahlen/resource/4dcb7976-f982-4bb5-8d01-955cd80711bd): Latin1, schlechter Header, nicht auf Sprengelebene
    * [GRW](https://www.data.gv.at/katalog/dataset/c92921b8-c831-4f5e-8866-ab6d73047bfe)
        * 1995: nicht auf Sprengelebene
        * 2000: nicht auf Sprengelebene
        * 2005: nicht auf Sprengelebene
        * 2010: nicht auf Sprengelebene

### Urheber_innenrecht

**1) Sind die Wahlergebnisse urheberrechtlich schützbar? (Ergebnisse bis dato auf data.gv.at unter CC BY, nicht Gemeinfrei)**

Outcome Diskussion mit Clemens Wass:

[https://openlaws.com/detail/6a174d1f-bfb1-41d5-afef-3fe4269392f5/de/MULTI](https://openlaws.com/detail/6a174d1f-bfb1-41d5-afef-3fe4269392f5/de/MULTI)

[https://openlaws.com/detail/a009cb6b-f25c-48b9-a2b8-147167a62816/de/MULTI](https://openlaws.com/detail/a009cb6b-f25c-48b9-a2b8-147167a62816/de/MULTI)

Ev auch Sammlung relevant [https://openlaws.com/detail/4c7ba4a3-243e-40b3-94ee-cc425769bc65/de/MULTI](https://openlaws.com/detail/4c7ba4a3-243e-40b3-94ee-cc425769bc65/de/MULTI)

Die Zahlen an sich können urheberrechtlich nicht geschützt werden, da Fakten und keine kreative Leistung. Die Struktur kann unter dem Leistungsschutzrecht geschützt werden, sprich der Aufwand der erbrachten Leistung um die Struktur zu erstellen.

Urheber für kreative Werke, Leistungsschutz nicht kreativ, aber es steckt Leistung dahinter (Argument: ist zwar nicht kreativ aber trotzdem schützenswert, weil viel Arbeit reingeflossen ist).

**2. Ist die Struktur eines Ergebnis-Spreadsheets unter dem Leistungsschutzrecht schützbar?**

Es könnte sich auf die Datenbank hinter dem CSV Export bezogen werden.

**TODO**
* Leistungsschutz §76c ansehen
* Man könnte mit §7 argumentieren → ansehen

Zu § 7: Ist eventuell eine Bekanntmachung laut § 7.

Zu §76c: Zumindest für Beschaffung und Überprüfung wird da schon Investiert.

**2) Steht das Wahlrecht unter urheberrechtlichen Schutz?**

## Vorhandene Daten (nicht Open)
* [data.gv.at: Suche "Wahlen"](https://www.data.gv.at/suche/?search-term=wahlen&searchIn=catalog)
* [Autnes](http://data.autnes.at/datadownload.htm)
* [BMI](http://www.bmi.gv.at/cms/BMI_Service/parteienverz/start.aspx)
* [Rechnungshof](http://www.rechnungshof.gv.at/sonderaufgaben/parteiengesetz.html)
* [European Election Database](http://www.nsd.uib.no/european_election_database/country/austria/)

### Daten die rund um Wahlen anfallen
* Ergebnisse in Echtzeit
* Wahlstationen
* Wahler_innenregister
* Kandidat_innen / Parteien
* Metadata über Wahl
* Wahlumfragen
* Kampagnenfinanzierung
* Medienberichterstattung
* Social Media
* Wahlmodelle
* Wählerstrom-Analyse

### Datenpacket
Es wäre interessant, ein Datenpacket zu einer Wahl anzubieten, welche als ZIP-Datei alle benötigten Daten beinhaltet. Sozusagen ein Bulk-Download der API.
* Readme
* Ergebnisse
- Gemeindegrenzen
* Wahlregister
* Kandidat_innen und/oder Parteien
* Kampagnenfinanzen

## Software

* [Google App](https://googlegeodevelopers.blogspot.co.at/2016/09/a-sizzling-open-source-release-for.html) → [Repo](https://github.com/google/election-au-2016)

## Python

- [Open Election Data Pipeline](http://docs.openelections.net/guide/)
- [https://github.com/fin/bpw16](https://github.com/fin/bpw16)

## Dateiformate
* [https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=ciq](https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=ciq) 

CSV
* Enthält keine Metadaten. Sehr weit verbreitet in der Nutzung.

XML
* Enthält Metadaten. Schlecht für Menschen.
* Election Markup Language
    * [https://en.wikipedia.org/wiki/Election_Markup_Language](https://en.wikipedia.org/wiki/Election_Markup_Language) 
    * [http://docs.oasis-open.org/election/eml/v5.0/EML-Process-Data-Requirements-v5.0.html](http://docs.oasis-open.org/election/eml/v5.0/EML-Process-Data-Requirements-v5.0.html) 
    * [https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=election](https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=election) 
    * [http://docs.oasis-open.org/election/eml/v5.0/os/EML-Schemas-v5.0/](http://docs.oasis-open.org/election/eml/v5.0/os/EML-Schemas-v5.0/) 
    * [http://docs.oasis-open.org/election/eml/v5.0/os/EML-Data-Dictionary-v5.0.html](http://docs.oasis-open.org/election/eml/v5.0/os/EML-Data-Dictionary-v5.0.html) 

JSON
* Enthält keine Metadaten. Gut für Hierarchien und komplexere Strukturen sowie für Web-Applikationen.

## Beispiel Georgien
in georgien gibt es eine unabhängige wahlbehörde, die heisst central election commission. die ist alleine für die wahldurchführung verantwortlich. georgien ist kein förderales system. dort werden die wahlsprengel ausgezählt, und die resultate werden dann an die district commission und dann an die central election commission gemeldet, und die stellt das direkt online wenn es da ist. das ist in der regel irgendwann zwischen 20:00 und 3:00 früh, weil die wahllokale länger offenhaben als viele kleine bei uns, und weil das auszählen nicht immer ganz effizient ist.

leider ändern die führ jede wahl die webseite und wie sie das praktisch veröffenltichen. ich schau mal, was ich aktuell dazu finde

aber: ja, resultate für jedes wahllokal werden online gestellt, und wenn alle da sind wird das ergebnis verkündet, das dann noch beeinsprucht werden kann. das amtliche endergebnis dauert bei uns ja auch eine woche oder 10 tage

[Website](http://cesko.ge/eng/)

The Central Election Commission in Georgia posted images of the polling station forms in near real-time for the 2012 Parliamentary Election, the 2013 Presidential Election, and the 2014 Municipal Elections. Colombia's National Registrar published image scans of polling station forms for the 2014 Senate Election. In 2012, Mexico's Federal Electoral Institute (IFE) posted the images and preliminary results at the polling station level (called "Actas") for the Presidential, Senate and Deputy Elections on their[PREP system](https://prep2012.ife.org.mx/prep/introduccion.html) website.
