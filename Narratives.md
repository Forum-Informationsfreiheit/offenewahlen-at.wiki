Hier sollen gute Argumentations-Linien für Offene Wahldaten gesammelt werden.

Die Fragen und Antworten sollen generell zur Kommunikation des Projekte und insbesondere für die [Forderungen](https://github.com/OKFNat/offenewahlen-at/wiki/Forderungen) genutzt werden.

Die zentrale Frage die zu beantworten ist: **Warum sollen Wahldaten offen gemacht werden?**

## Abstrakt

* Integrität der Wahlen sicherstellen
* **Improve the inclusiveness** of traditionally marginalized groups when, for example, citizens organizations use information to advocate for the accessibility of polling station or for ballots in local languages;
* **Reduce tension** when, for example, election monitoring organizations combine results data with their assessment of the election day process and make early projections of the results;
* **Generate new insights** when, for example, citizen organizations combine results data with information on the location of political violence.
* **Increase the transparency** of individual election processes when, for example, citizen election monitoring organizations combine it with their monitoring efforts;
* Nicht diskriminierend: keine Barrieren in der Nutzung. Keine Anfordungen an Nutzungszweck, keine Registrierung oder Ähnliches. Anonymer Zugang zu Daten!
* **Improve the effectiveness of an election management body** when, for example, it allows voters to check those registered at their address or when the images of results forms are released and citizens can check the transcription of results;
* **Increase voter participation** in elections when, for example, citizen organizations use registration rates to help historically marginalized populations register to vote or when political parties use the information in voter outreach;
* **Increase citizen engagement** when, for example, the results of individual polling stations are released and voters can check the results of their station and compare it to nearby stations;
* Technologischen Möglichkeiten
* Vertrauen wieder herstellen, sauberen Prozess, Vorzeige-Land werden, Fehlervermeidung in Zukunft, 
* Beteiligung und Chancen statt Angst vor Fehlern
* Wahlbehörden und andere Akteure bei Wahlen rechenschaftspflichtig halten
* Qualitätssicherung eines kritischen Prozesses
* Etablierung einer aufgeklärten Fehlerkultur
* Gleichberechtiger Zugang zu Information
* Qualitäts Sicherung


## Konkret

**Q1. Warum offen lizenziert?**

**A:** Das Urheberrecht für die Werke ist der wichtigste Punkt für Open Data. Dabei ist sich an die Open Definition und den Open Government Data Grundsätzen zu orientieren. Das BMI erlaubt aktuell die Nutzung, nimmt aber kommerzielle Aktivitäten aus. Dies ist eine unnötige Barriere die Innovation verhindert. Weiters ist die Klausel rechtlich nicht klar definiert, und so betrifft dies auch die Wikipedia, da auch diese Ein- und Ausnahmen hat. Es ist davor prinzipiell zu prüfen, ob die Daten überhaupt dem Urheberrecht oder einem anderen rechtlichen Schutz wie dem Leistungsschutzrecht unterliegen. An und für sich ist Public Domain für öffentliche Daten vorzuziehen, ansonst ist der Open Government Data Standard in Österreich für Daten und Content die CC BY 3.0 AT Lizenz.

Most of the data collected by governments should by law be public data -- and "public data" should be open to, and shared with, the public. Indeed, just as elections and government belong to the people, public data belongs to the people

nutzen, aufbauen und teilen für jeden Zweck. Open Definition. Public Domain zu bevorzugen (in AT explizite Public Domain Dedication machen!). Best Practice: Argentinien


**Q2. Warum für alle zugänglich?**

**A:** 


**Q3. Warum zeitnah um 17h und nicht erst nach amtlicher Anerkennung des Ergebnisses?**

**A:** Die Ergebnisse sollen unmittelbar nach Wahlschluss (17:00 Uhr) zugänglich sein - für alle gleichzeitig. Zentrale Überlegung hier ist: So schnell wie möglich, wie die Auszählungen in einer nützlich verwendbaren Qualität vorhanden sind. Da die Prozessabschnitte der Wahlen voneinander abhängig sind und aufeinander aufbauen, ist dies ein sehr wichtiger Punkt. Dabei werden Daten regelmäßig aktualisiert werden, weshalb das auffinden und identifizieren von Änderungen schnell und einfach sein soll. Daten gleich zu veröffentlichen zeigt, dass der Prozess vertrauenswürdig und integer ist. Dabei sollen keine Diskriminierungen auftreten: keine Barrieren in der Nutzung, keine Anfordungen an den Nutzungszweck, keine Registrierung oder Ähnliches. Es soll ein anonymer Zugang ermöglicht werden.

Daten können als nicht amtlich markiert werden

so schnell wie möglich wie sie nützlich vorhanden sind. Da die Prozessabschnitte der Wahlen interdependent sind und aufeinander aufbauen, ist dies ein sehr wichtiger Punkt. Dabei müssen Daten regelmäßig aktualisiert werden, weshalb Nutzer_innen schnell die Änderungen auffinden und identifizieren sollen können. Daten gleich zu veröffentlichen zeigt, dass der Prozess vertrauenswürdig ist. Beispiel Ergebnisse Wahllokal: Wenn es zu veränderungen kommt, müssen a) die Daten explizit die Änderung beinhalten, b) warum die Änderungen gemacht wurden und c) wann diese gemacht wurden.


**Q4. Warum einen offenen Datenstandard?**

**A:** Attribute sowie Struktur für die einzelnen Datensets müssen klar definiert und verständlich sein sowie versioniert und offen dokumentiert werden. Zur Ausarbeitung soll vom BMI gemeinsam mit der Community ein Prozess gestartet werden, welcher Personen aus den Medienhäusern, der Wissenschaft, EntwicklerInnen, der Open Data Community und Zivilgesellschaft einbindet. Hierzu folgen demnächst detailiertere Informationen.


**Q5. Warum granular auf Sprengelebene?**

**A:** Die Daten sollen in möglichst kleiner räumlicher und zeitlicher Granularität (Auflösung) und Detail angeboten werden. Also nicht aggregiert oder verändert, sondern die Rohdaten (z. B. Wahlergebnisse auf Sprengelebene). Dies ist wichtig für Transparenz und Rechenschaft und um Betrug und Fehler zu finden. Die [G8 Open Data Charter (and Technical Annex)](https://www.gov.uk/government/publications/open-data-charter/g8-open-data-charter-and-technical-annex#principle-2-quality-and-quantity) führt dazu an, Daten sollen “in their original, unmodified form and at the finest level of granularity available.” zugänglich gemacht werden.

kleinste möglichke Granularität und Detail. Nicht aggregiert oder verändert. Rohdaten! Wichtig für Transparenz und Rechenschaft. Wichtig um Betrug und Fehler zu finden.


**Q6. Warum in JSON?**

**A:** 


**Q7. Warum Daten zum gesamten Wahlprozess?**

**A:** Das Ergebnis als CSV ist ein guter erster Schritt, aber ohne zusätzliche Daten (Metadaten, Attributbeschreibungen, Dokumentation) kann damit nicht viel gemacht werden. Besonders wichtig sind hier die geographischen Informationen zu den Sprengeln und Wahlstationen, die Informationen zur Wahl sowie die Gemeindekennzahlen. Dies ermöglicht die Verknüpfung mit anderen Daten, das Zeichnen von Karten und oder andere Anwendungen.


**Q8. Was, wenn die Daten absichtlich oder unabsichtlich falsch verwendet werden?**

**A:** 


**Q9: Warum maschinenlesbar in offenem Dateiformat?**

**A:** Die Daten sollen maschinenlesbar in einem offenen Dateiformat vorhanden sein. Dies soll es Computern einfach ermöglichen die Daten auszulesen und zu verwenden sowie die langfristige Nutzung der Daten sicherstellen. Hier haben sich CSV und JSON als Standard etabliert. Das soll aber nicht die Darstellung für Menschen abschaffen. Die Ergebnisse sollen auch weiterhin auf der Website vom BMI dargestellt werden.

Beispiel für Unterschied zwischen human und machine readable: Cover eines Magazins und Barcode dazu. Keine PDF’s (nur ergänzend)

Proprietär ist nicht auf Langfristigkeit ausgelegt. → CSV, JSON, XML


**Q10: Warum via API?**

**A:** Die Daten sollen online über eine offene Schnittstelle (API) verfügbar gemacht und als JSON zur Verfügung gestellt werden. Die Verbindung sollte über https gesichert sein, um die Integrität der Daten und die Authentizität des Absenders bei der Übertragung sicherstellen zu können.

Frei im Internet zugänglich: keine monetären Kosten. Leicht auffindbar. SEO, Sitemap. 


**Q11: Warum permanent zugänglich?**

**A:** Die Daten sollen permanent zugänglich gemacht werden. Dazu benötigt es einen stabilen Web-Service und einen permanenten Identifier (URL).

unendlich lange. Stabiler Service. zB Archiv oder Repository. Permantente URL verwenden.


**Q12: Warum rückwirkend auf vergangene Ergebnisse?**

**A:** Um Vergleiche über längere Zeiträume machen und die politische Veränderung Österreichs kartieren zu können, braucht es auch rückwirkend die Ergebnisse aus vergangenen Wahlen.

Die Seite wird versioniert. Aktuell liegt sie unter der Version 1 vor, bei genügend Änderungen wird eine Version hochgezählt.


**Q13: Warum Daten zum gesamten Wahlprozess?**

**A:** Vor und nach dem Wahltag fallen eine Vielzahl an Daten an, die für das Nutzen der Daten und dem Verständnis der Wahlen essentiell sind. Kurz aufgelistet die Wichtigsten:

* Wahlen: Die Rahmenbedingungen der Wahl. Wann wird gewählt? Wo wird gewählt? Was wird gewählt? Wie wird gewählt?
* Nominierung: KandidatInnen mitsamt zugehöriger Partei (wichtig: Unique ID’s!),
* Informationen zu Wahlbeschwerden, Wahlanfechtungen und Auflösungen Es soll auch explizit erwähnt werden, dass viele interessante Daten nicht in der Hand des Staates, sondern bei den Medien (Berichterstattung), Forschungsinstituten (Umfragen, Studien) und BürgerInnen (Social Media) liegen. Dies liegt zwar nicht im Verantwortungsbereich des Bundesministeriums für Inneres, hat aber auch erhebliches öffentliches Interesse und sollte möglichst offen zugänglich gemacht werden.

Daten zu Finanzierung, wie Ein- und Ausgaben der Parteien oder öffentliche und private Zuwendungen unterliegen nicht der Verantwortung des BMI, sondern sind Teil des Parteiengesetz. Daher wird dies nicht in den Forderungen aufgelistet, ist aber ein sehr wichtiger Teil für integere Wahlen.


**Q14: Warum komplett und als Ganzes?**

**A:** Ist besonders wichtig, wenn es einen geographischen Faktor zu den Wahlen gibt. Die Daten sollen in einer Datei zugänglich sein. Komplett bedeutet auch, dass es eine umfassende Dokumentation zu den Daten gibt. Mind. Inhalt: Struktur der Daten, Felder, Abkürzungen, Variablen, wie die Daten gesammelt, zweck der Sammlung, Zielgruppe, Links zu weiterführenden Daten, Kontakt bei Fragen und Labels. → G8 Open Data Charter: "Vollständig beschrieben um Nutzer_innen die Daten vollständig zu verstehen."

Es sollen keine Daten fehlen und ein kompletter Download in einer Datei (bulk) der Daten angeboten werden. Dies ist besonders wichtig, wenn es einen geographischen Faktor zu den Wahlen gibt. Komplett bedeutet auch, dass es eine umfassende Dokumentation zu den Daten gibt. Mindestinhalt sind Struktur der Daten, Felder, Abkürzungen, Variablen, wie die Daten gesammelt wurden, Zweck der Sammlung, Zielgruppe, Links zu weiterführenden Daten und Kontakt für Fragen.

## Stories

In 2008, the Parliament of Georgia in consultation with the Central Election Commission (CEC) passed a law](http://www.openelectiondata.net/en/guide/electoral-integrity/public-confidence/#footnote-1) requiring the immediate publication of preliminary results for all polling stations on the CEC website.


Leaders of the G8 governments explicitly acknowledged the importance of this principle when they signed the[ G8 Open Data Charter (and Technical Annex)](https://www.gov.uk/government/publications/open-data-charter/g8-open-data-charter-and-technical-annex#principle-2-quality-and-quantity) in June of 2013. In the Open Data Charter, the governments of Canada, France, Germany, Italy, Japan, Russia, the United States and the United Kingdom commit to releasing high-quality open data and state that the data will be "in their original, unmodified form and **at the finest level of granularity available**."
