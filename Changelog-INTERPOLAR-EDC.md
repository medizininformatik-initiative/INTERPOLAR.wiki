Kommt es zu Änderungen bei den Erfassungsbögen (REDCap, Frontend), sollte folgendes beachtet werden:
* Neue Felder kommen hinzu, bisherige bleiben erhalten; es werden keine Felder gelöscht
* neue Felder anlegen, wenn
   * sich die Bedeutung bzw. der Inhalt ändert
   * sich ValueSets ändern, z.B. statt m|w -> m|w|o
* ein geändertes Feld sollte mit einem Suffix versehen werden: feldA -> feldA_01
   * feldA bleibt erhalten, wird aber nicht mehr befüllt bzw. verwendet
   * feldA_01 wird anstelle von feldA befüllt bzw. verwendet
* cds_hub DB muss entspr. angepasst werden, dh. neue Felder müssen dort angelegt werden (SQL-Scripte)
* Es muss dokumentiert werden, wann welche Änderung gemacht wurde und welche Auswirkungen dies auf Auswertungen hat sowie welche Maßnahmen ggf. ergriffen werden müssen, damit eine Auswertung möglich bleibt.

Änderungen an den Erfassungsbögen (REDCap) werden auf dieser Seite dokumentiert.
Zudem sind die Versionen der REDCap-Fragebögen (Instrumente) im [MII SharePoint](https://tmfev.sharepoint.com/:f:/r/sites/tmf/mi-i/Modul3Projekte/INTERPOLAR/5_Referenzarchitektur/eDataCapture?csf=1&web=1&e=abNff8) abzulegen bzw. einsehbar.
Darauf folgende Änderungen an der INTERPOLAR Datenbank sind in der Änderungsverfolgung im Github nachvollziehbar, z.B. für die [Frontend-Tabellen](https://github.com/medizininformatik-initiative/INTERPOLAR/blob/main/Postgres-cds_hub/init/43_cre_table_frontend_log.sql).

Es sollen tabellarisch die folgenden Angaben gemacht werden:
* Datum
* Author / Person, die die Änderung gemacht hat
* betroffene Felder
* Beschreibung inkl. Begründung und Hinweisen zu den Änderungen sowie wie damit z.B. bei Auswertungen verfahren werden soll. \
  Beispiel: "_Das ValueSet für das Feld 'Geschlecht' (Field name: pat_geschlecht) wurde von 'männlich | weiblich | unbekannt' in 'männlich | weiblich | andere | unbekannt' geändert. Bei Auswertungen sollen die Codes 'unbekannt' und 'andere' zu 'unbekannt' zusammengefasst werden._"
* Test: Ist ein Test (Daten-Export eines bisherigen Projektes und Import in ein neues Projekt) erfolgt?

| Datum | Author | betroffene Felder | Beschreibung | Test 
| --- | --- | --- | --- | --- |
| _neuer Eintrag_ |  |  |  |
| 30.09.2024 | MvB | alle Felder | Initiale Version | Test ist erfolgt |
| 17.03.2025 | MvB | mrp_ip_klasse | Initiale Version stillgelegt (@HIDDEN), da sich die Ausprägung der Interpolarklassen geändert hat. | Test ist nicht erfolgt |
| 17.03.2025 | MvB | mrp_ip_klasse_01 | neue Version von mrp_ip_klasse mit Ausprägungen:<br> 1, Drug-Drug <br> 2, Drug-Disease <br> 3, Drug-Niereninsuffizienz | Test ist nicht erfolgt |
| 17.03.2025 | MvB | mrp_ip_klasse_labor | initiale Version stillgelegt (@HIDDEN), da sich betreffende Interpolarklassen geändert hat | Test ist nicht erfolgt |
| 17.03.2025 | MvB | mrp_ip_klasse_nieren_insuf | Neue Version von mrp_ip_klasse_labor mit Ausprägungen: <br> 1, 60-89 ml/min/1,73m²<br> 2, 45-59 ml/min/1,73m² <br> 3, 30-44 ml/min/1,73m² <br> 4, 15-29 ml/min/1,73m² <br> 5, <15 ml/min/1,73m² und/oder Nierenersatzverfahren. <br> Es wurde eine neuen Variable gewählt, da hier ein anderes Konstrukt abgebildet wird, als zuvor. Bei Auswertung würden wahrscheinlich Eingaben aus veraltetem Item hinsichtlich vorliegender Niereninsuffizienz aggregiert werden. | Test ist nicht erfolgt |
| 17.03.2025 | MvB | ret_ip_klasse | Initiale Version stillgelegt (@HIDDEN), da sich die Ausprägung der Interpolarklassen geändert hat. | Test ist nicht erfolgt |
| 17.03.2025 | MvB | ret_ip_klasse_01 | Neue Version von ret_ip_klasse mit Ausprägungen:<br> 1, Drug-Drug <br> 2, Drug-Disease <br> 3, Drug-Niereninsuffizienz | Test ist nicht erfolgt |
| 17.03.2025 | MvB | ret_ip_klasse_labor | Initiale Version stillgelegt (@HIDDEN), da sich betreffende Interpolarklassen geändert hat. | Test ist nicht erfolgt |
| 17.03.2025 | MvB | ret_ip_klasse_nieren_insuf | Neue Version von ret_ip_klasse_labor mit Ausprägungen: <br> 1, 60-89 ml/min/1,73m²<br> 2, 45-59 ml/min/1,73m² <br> 3, 30-44 ml/min/1,73m² <br> 4, 15-29 ml/min/1,73m² <br> 5, <15 ml/min/1,73m² und/oder Nierenersatzverfahren. <br>Es wurde eine neuen Variable gewählt, da hier ein anderes Konstrukt abgebildet wird, als zuvor. Bei Auswertung würden wahrscheinlich Eingaben aus veraltetem Item hinsichtlich vorliegender Niereninsuffizienz aggregiert werden. | Test ist nicht erfolgt |
