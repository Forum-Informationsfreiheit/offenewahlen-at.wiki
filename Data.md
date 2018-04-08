Wahlen und Daten - von offen bis geschlossen, von Verwaltung bis Wissenschaft, von Formaten bis zu Software zum Verwenden. 

**Inhaltsverzeichnis**
* [Datenquelle](#datenquellen)
* [Datenqualität](#datenqualität)
* [Datenstandard](#datenstandard)
* [Liste Daten](#liste-daten)
* [Diskussion UrheberInnenrecht](#diskussion-urheberinnenrecht)
* [Software](#software)
* [Beispiel Georgien](#beispiel-georgien)

## Wahlergebnisse

Generell sind die Ergebnisse auf der Website des [Bundesministeriums für Inneres](http://www.bmi.gv.at/412/) zu finden. Die unter einer freien Lizenz stehenden Ergebnisse werden auf [data.gv.at](http://data.gv.at/) veröffentlicht. 

### Bundeswahlen (BMI)

* EU Wahl [2014](https://www.data.gv.at/katalog/dataset/2b10a91b-51d5-4e34-b992-8fd3a3121f0d) → nicht auf Sprengelebene, nicht UTF8
* [NRW13](https://www.data.gv.at/katalog/dataset/09716341-2bea-4298-9525-e936d8247d19)

### Land Niederösterreich

**LTW**
* [2008](https://www.data.gv.at/katalog/dataset/ad0033dd-231e-440f-936f-1d6eecc50018): Latin1, schlechter Header, nicht auf Sprengelebene
* [2003](https://www.data.gv.at/katalog/dataset/c4ca1ffc-e8f1-4ce9-8acc-35a2f667b75b): Latin1, schlechter Header, nicht auf Sprengelebene
* [2013](https://www.data.gv.at/katalog/dataset/cc80fb78-6ede-4032-bed3-663c11629894): Latin1, schlechter Header, nicht auf Sprengelebene
* [1998](https://www.data.gv.at/katalog/dataset/land-noe-landtagswahlen/resource/4dcb7976-f982-4bb5-8d01-955cd80711bd): Latin1, schlechter Header, nicht auf Sprengelebene

**[GRW](https://www.data.gv.at/katalog/dataset/c92921b8-c831-4f5e-8866-ab6d73047bfe)**
* 1995: nicht auf Sprengelebene
* 2000: nicht auf Sprengelebene
* 2005: nicht auf Sprengelebene
* 2010: nicht auf Sprengelebene

### Land Wien

[Stadt Wien](https://www.wien.gv.at/politik/wahlen/index.html)

**Volksbefragungen**

* seit 2013

**GRW**

* 2005
* 2010
* 2015

**Bezirksvertretung**

* 2005
* 2010
* 2015
* 2016

### Burgenland

[Land Burgenland](https://apps.bgld.gv.at/web/egov.nsf/xpWahlen.xsp)

### Kärnten

[Land Kärnten](https://www.ktn.gv.at/Land/Wahlen)

### Niederösterreich

[Land Niederösterreich](http://www.noe.gv.at/Politik-Verwaltung/Wahlen.html)

### Oberösterreich

[Land Oberösterreich](http://www.land-oberoesterreich.gv.at/12754.htm) 

### Salzburg

[Land Salzburg](https://www.salzburg.gv.at/pol/wahl)

### Steiermark

[Land Steiermark](http://www.verwaltung.steiermark.at/cms/beitrag/11679987/74837604/) 

### Tirol

[Land Tirol](https://wahlen.tirol.gv.at/)

### Vorarlberg

[Land Vorarlberg](http://www.vorarlberg.at/wahlen)

## USA

* [2016 United States Presidential Election Tweet Ids](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi%3A10.7910%2FDVN%2FPDI7IN)

## Wissenschaft

* [GESIS FDZ Wahlen](http://www.gesis.org/das-institut/kompetenzzentren/fdz-wahlen/)
* [http://asv.informatik.uni-leipzig.de/download/sentiws.html](http://asv.informatik.uni-leipzig.de/download/sentiws.html)
* [European Social Survey](http://www.europeansocialsurvey.org/)
    * [Austria](http://www.europeansocialsurvey.org/data/country.html?c=austria)
    * [Politics](http://www.europeansocialsurvey.org/data/themes.html?t=politics)
* [Autnes](http://data.autnes.at/datadownload.htm)
* [Rechnungshof](http://www.rechnungshof.gv.at/sonderaufgaben/parteiengesetz.html)
* [European Election Database](http://www.nsd.uib.no/european_election_database/country/austria/)

## Weitere Daten

* [Parlament](https://www.parlament.gv.at/WWER/NR/)
* [EveryPolitician](http://everypolitician.org/)
  * [Wikidata:EveryPolitician](https://www.wikidata.org/w/index.php?title=Wikidata:EveryPolitician)
* [Offenes Parlament](https://offenesparlament.at/)
  * [Personen](https://offenesparlament.at/personen/XXV/)
* [Meine Abgeordneten](https://www.meineabgeordneten.at/)
* [Parteispende.at](http://parteispende.at/)
* [Neuwal](http://neuwal.com/)

## Datenqualität

Die Daten in AT liegen überwiegend in xls und/oder csv vor, die Struktur ist sehr unterschiedlich, angefangen vom Aufbau bis hin zu den vorhandenen Daten

Die erfassten Stimmen werden von der niedrigsten bis zur höchsten Wahlbehörde gemeldet: Sprengel → Gemeinde → Bezirk → Landes → Bundes

Die Ergebnisse auf Sprengelebene werden nicht dokumentiert, sondern nur weitergemeldet.

Das BMI stellt dann die Daten auf einen FTP oder push ihn via FTP auf Wunschort in Form eines Spreadsheet für die APA und den ORF. Die APA bereitet die Daten dann für weitere Medienhäuser auf (XML?). Alle haben mit den selben schlechten Daten zu kämpfen. Die Probleme treten in verschiedenen Medienhäusern in verschiedener Form auf, auch immer wieder.

Landtagswahlen: Die Zeitungen bekommen hier direkten Zugang bei der Landeswahlbehörden auf die orginal Daten (Zumindest in der Steiermark so)

## Datenstandard

Siehe dazu [API Specification](https://github.com/OKFNat/offenewahlen-api-specification).

## Liste Daten

Eine Auflistung an Daten, die während einer Wahl anfallen, sowohl von öffentlicher wie auch von privater Seite.

Ein möglichst umfassender Zugang zu Information ist von kritischer Relevanz für eine Wahl, denn nur so kann deren Integrität kontrolliert werden.

* Rechtliches Rahmenwerk: Wahlrecht und andere legislative Texte die sich auf Wahlen beziehen inklusive Texte von der Wahlbehörde.
* Wahlgrenzen (Distrikte): 
* Wahlbehörden und Administration: sollen unabhängig sein. Informationen über die Wahlbehörden sind für die Vertrauensbildung sehr wichtig, zB Infos zu Angestellten und Beisitzer_innen.  
* Wahlbehörden-Prozesse: Infos über die Prozesse der Wahlbehörden um Entscheidungen zu den Wahlen nachvollziehen zu können.
* Parteien-Registrierung: nicht wirklich relevant
* Wahl Qualifikationen: nicht wirklich relevant
* Wahlkampagnen: Zeitfenster der Kampagne
* Wahllisten
* Kandidat_innen
* Parteien
* Kampagnenfinanzierung: alle Einnahmen und Ausgaben um Kandidat_innen und/oder Partei zu bewerben. 
    * Einnahmen: Öffentlich und Privat. Manchmal Limits: Obergrenze Ausgaben, Untergrenze Meldung. Prozesse zur Kontrolle der Einhaltung der Regeln gehört auch dazu. Direkt (Geld) und indirekt (Zugang zu Services wie Medien, Staatseigentum, Drucksorten.
    * Ausgaben: Inflationär angepasste Werte. 
* Wahlregistrierung
* Wahl-Bildung
* Wahllokale
* Wahlergebnisse: Am Wahltag in Echtzeit sowie das amtliche Ergebnis
* Wahlbeschwerden, Wahlanfechtung und deren Auflösung
* Wahler_innenregister
* Wahlumfragen
* Medienberichterstattung
* Social Media
* Wahlmodelle
* Wählerstrom-Analyse

## Diskussion UrheberInnenrecht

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

## Software

* [Google App](https://googlegeodevelopers.blogspot.co.at/2016/09/a-sizzling-open-source-release-for.html) → [Repo](https://github.com/google/election-au-2016)
* [Michael Kreil - Twitter Analysis](https://github.com/MichaelKreil/twitter-analysis)
* [Social Feed Manager](https://gwu-libraries.github.io/sfm-ui/)

**Python**
- [Open Election Data Pipeline](http://docs.openelections.net/guide/)
- [https://github.com/fin/bpw16](https://github.com/fin/bpw16)

## Beispiel Georgien

in georgien gibt es eine unabhängige wahlbehörde, die heisst central election commission. die ist alleine für die wahldurchführung verantwortlich. georgien ist kein förderales system. dort werden die wahlsprengel ausgezählt, und die resultate werden dann an die district commission und dann an die central election commission gemeldet, und die stellt das direkt online wenn es da ist. das ist in der regel irgendwann zwischen 20:00 und 3:00 früh, weil die wahllokale länger offenhaben als viele kleine bei uns, und weil das auszählen nicht immer ganz effizient ist.

leider ändern die führ jede wahl die webseite und wie sie das praktisch veröffenltichen. ich schau mal, was ich aktuell dazu finde

aber: ja, resultate für jedes wahllokal werden online gestellt, und wenn alle da sind wird das ergebnis verkündet, das dann noch beeinsprucht werden kann. das amtliche endergebnis dauert bei uns ja auch eine woche oder 10 tage

[Website](http://cesko.ge/eng/)

The Central Election Commission in Georgia posted images of the polling station forms in near real-time for the 2012 Parliamentary Election, the 2013 Presidential Election, and the 2014 Municipal Elections. Colombia's National Registrar published image scans of polling station forms for the 2014 Senate Election. In 2012, Mexico's Federal Electoral Institute (IFE) posted the images and preliminary results at the polling station level (called "Actas") for the Presidential, Senate and Deputy Elections on their[PREP system](https://prep2012.ife.org.mx/prep/introduccion.html) website.
