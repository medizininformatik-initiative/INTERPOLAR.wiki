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
Zudem sind die Versionen der REDCap-Fragebögen (Instrumente) im [MII SharePoint](https://tmfev.sharepoint.com/:f:/r/sites/tmf/mi-i/Modul3Projekte/INTERPOLAR/5_Referenzarchitektur/eDataCapture?csf=1&web=1&e=abNff8) abzulegen bzw. einsehbar. Bei werden Projekt-Dateien, die passend zu einem Release sind, umbenannt - es wird die Versionsnummer (z.B. "_v0.2.9") an die Datei angehängt.
Darauf folgende Änderungen an der INTERPOLAR Datenbank sind in der Änderungsverfolgung im Github nachvollziehbar, z.B. für die [Frontend-Tabellen](https://github.com/medizininformatik-initiative/INTERPOLAR/blob/main/Postgres-cds_hub/init/43_cre_table_frontend_log.sql).

Es sollen tabellarisch die folgenden Angaben gemacht werden:
* Datum
* Version
* Author / Person, die die Änderung gemacht hat
* betroffene Felder
* Beschreibung inkl. Begründung und Hinweisen zu den Änderungen sowie wie damit z.B. bei Auswertungen verfahren werden soll. \
  Beispiel: "_Das ValueSet für das Feld 'Geschlecht' (Field name: pat_geschlecht) wurde von 'männlich | weiblich | unbekannt' in 'männlich | weiblich | andere | unbekannt' geändert. Bei Auswertungen sollen die Codes 'unbekannt' und 'andere' zu 'unbekannt' zusammengefasst werden._"
* Test: Ist ein Test (Daten-Export eines bisherigen Projektes und Import in ein neues Projekt) erfolgt?

| Datum | Version | Author | betroffene Felder | Beschreibung | Test 
| --- | --- | --- | --- | --- | --- |
30.03.2026 | v1.7.0 | MvB | ret_gewiss_mrpkonzept1 <br> ret_gewiss_mrpkonzept2 | Retrolektive MRP-Bewertung: Freitext zur Spezifikation von ret_gewiss_grund1_abl_01 <br> ret_gewiss_grund2_abl_01 hinzugefügt | Test sind im REDCap-Test erfolgt.|
30.03.2026 | v1.7.0 | MvB | ret_gewiss_grund1_abl_01 <br> ret_gewiss_grund2_abl_01| Retrolektive MRP-Bewertung: Neue Version aufgrund von geändertem Valueset: 5, "MRP-Konzept zu unspezifisch" hinzugefügt | Test sind im REDCap-Test erfolgt.|
04.03.2026 | v1.7.0 | MvB | ret_gewiss_trigger1_falsch_01 <br> ret_gewiss_trigger2_falsch_01 | Retrolektive MRP-Bewertung: Neue Version aufgrund von geändertem Valueset:  <br> 1 [ret_atc1] <br> 2 [ret_atc2] <br> 3 [ret_ip_klasse_disease] <br> 4 [ret_ip_klasse_nieren_insuf] <br> in <br> 3 [ret_ip_klasse_disease] <br> 4 [ret_ip_klasse_nieren_insuf] <br> 5 [ret_atc1_2026] <br> 6 [ret_atc2_2026] | Test sind im REDCap-Test erfolgt.|
03.03.2026 | v1.7.0 | MvB | ret_atc1_2026 <br> ret_atc2_2026 | Retrolektive MRP-Bewertung: Update der ATC-Listen auf Stand 2026 und Steuerung der bisherigen Datenfelder abhängig von enthalten Werten (ret_atc1+2). | Test sind im REDCap-Test erfolgt.|
 03.03.2026 | v1.7.0 | MvB | mrp_atc1_2026 <br> mrp_atc2_2026 <br> mrp_atc3_2026 <br> mrp_atc4_2026 <br> mrp_atc5_2026| MRP-Dokumentation / -Validierung: Update der ATC-Listen auf Stand 2026 und Steuerung der bisherigen Datenfelder abhängig von enthalten Werten (mrp_atc1-5). | Test sind im REDCap-Test erfolgt.|
 10.02.2026 | v1.5.1 | MvB | ret_ip_klasse_nieren_insuf bzw. das Anzeigefeld ret_femb_7 | Retrolektive MRP-Bewertung: Felder werden nicht benötigt und auf @HIDDEN gesetzt. | Test sind im REDCap-Test erfolgt.|
| 03.12.2025 | v1.4.2 | MvB | ret_gewiss_trigger1_falsch <br> ret_gewiss_datengrundl1_1 <br> ret_gewiss_datengrundl1_1_oth <br> ret_gewiss_datengrundl1_2 <br> ret_gewiss_datengrundl1_2_oth <br> ret_gewiss_datengrundl2_1 <br> ret_gewiss_datengrundl2_1_oth <br> ret_gewiss_datengrundl2_2 <br> ret_gewiss_datengrundl2_2_oth | Retrolektive MRP-Bewertung: Erweiterung der Bewertungsabfrage zu <br> MRP nicht bestätigt --> <br> sachlich richtig aber falsche Datengrundlage | Test sind im REDCap-Test erfolgt.|
| 03.12.2025 | v1.4.2 | MvB | ret_meda_dat_referenz | Retrolektive MRP-Bewertung: Datumsfeld für einfache Nutzerreferenz auf Datum zugrundeliegender Medikationsanalyse | Test sind im REDCap-Test erfolgt.|
| 04.07.2025 | v1.0.1 | MvB | ret_bewerter2_pipeline | Behebung eines Schreibfehlers bei Wiedereinfügung ret_bewerter2_pipline --> ret_bewerter2_pipeline | Test sind im REDCap-Test erfolgt.|
| 04.07.2025 | v1.0.1 | MvB | ret_bewerter2_pipeline / ret_bewerter3 | Zuvor entfallene Arbeitsfelder zur Übereinstimmung mit der Datenbank wieder eingefügt | Test sind im REDCap-Test erfolgt.|
| 27.06.2025 | v1.0.0 | MvB | ret_id | Kreierung der ret_id in REDCap entfernt, damit die ID importiert werden kann | Test sind im REDCap-Test erfolgt.|
| 12.06.2025 | v1.0.0 | MvB | db_filter_5 <br> db_filter_6 <br> db_filter_7 <br> db_filter_8 | Zusammenfassung von Dashbordfilterkomponenten in einem Trigger | Test: Bei erstmaliger Implementierung der Version 1.0.0 muss unter Application Data Quality Rule H (Incorrect values for calculated fields) ausgeführt werden|
| 15.05.2025 | v0.2.10 | MvB | projekt_versionsnummer | Patient-Instrument: Verstecktes Feld, in dem die aktuelle Versionsnummer des TS-Release mitgeführt wird hinzugefügt, um die Version der Komponenten gegeneinander abgleichen zu können.<br><strong>Muss manuell gepflegt werden!</strong> | Test ist nicht erforderlich. |
| 23.04.2025 | v0.2.10 | ST | meda_femb_8 -> fall_femb_8, fall_gewicht_aktl_einheit, fall_groesse_aktl_einheit, meda_gewicht_aktl_einheit, meda_groesse_aktl_einheit | Fall-Instrument: Layout angepasst, so dass die beiden Einheiten-Felder fall_gewicht_aktl_einheit und fall_groesse_einheit statt fixer Strings "kg" / "cm" verwendet werden. Bei beiden Feldern wurde das @HIDDEN entfernt.  <br> *_groesse_aktl_einheit wurde von einem Freitextfeld in eine Code-Liste (Drop-Down) geändert (m, cm). <br> *_gewicht_aktl_einheit wurde von einem Freitextfeld in eine Code-Liste (Drop-Down) geändert (kg, g).| Test sind im REDCap-Test erfolgt. |
| 11.04.2025 | v0.2.9 | MvB | mrp_entd_dat | Initiale Version stillgelegt (@HIDDEN), da die ursprünglich erfolgte Zuordnung zur Medikationsanalyse nun über Formular-IDs abgebildet wird | Test ist nicht erfolgt |
| 07.04.2025 | v0.2.9 | MvB | meda_gewicht_aktl_einheit / meda_groesse_einheit | Initiale Version stillgelegt (@HIDDEN), da Einheiten von Freitext in kg/cm umgerechnet und ausgewiesen werden | Test ist nicht erfolgt |
| 07.04.2025 | v0.2.9 | MvB | fall_gewicht_aktl_einheit / fall_groesse_einheit | Initiale Version stillgelegt (@HIDDEN), da Einheiten von Freitext in kg/cm umgerechnet und ausgewiesen werden | Test ist nicht erfolgt |
| 24.03.2025 | v0.2.9 | MvB | fall_fhir_enc_id | Neues Feld zur besseren Abgrenzung von <strong>fall_id</strong> (FHIR vs. KIS-IDs) | Test ist nicht erfolgt |
| 24.03.2025 | v0.2.9 | MvB | ret_additional_values | Für potentielle zusätzliche Werte @HIDDEN hinzugefügt | Test ist nicht erfolgt |
| 24.03.2025 | v0.2.9 | MvB | mrp_additional_values | Für potentielle zusätzliche Werte @HIDDEN hinzugefügt | Test ist nicht erfolgt |
| 24.03.2025 | v0.2.9 | MvB | meda_additional_values | Für potentielle zusätzliche Werte @HIDDEN hinzugefügt | Test ist nicht erfolgt |
| 24.03.2025 | v0.2.9 | MvB | fall_additional_values | Für potentielle zusätzliche Werte @HIDDEN hinzugefügt | Test ist nicht erfolgt |
| 24.03.2025 | v0.2.9 | MvB | pat_additional_values | Für potentielle zusätzliche Werte @HIDDEN hinzugefügt | Test ist nicht erfolgt |
| 17.03.2025 | v0.2.8 | MvB | ret_ip_klasse_nieren_insuf | Neue Version von <strong>ret_ip_klasse_labor</strong> mit Ausprägungen: <br> 1, 60-89 ml/min/1,73m²<br> 2, 45-59 ml/min/1,73m² <br> 3, 30-44 ml/min/1,73m² <br> 4, 15-29 ml/min/1,73m² <br> 5, <15 ml/min/1,73m² und/oder Nierenersatzverfahren. <br>Es wurde eine neuen Variable gewählt, da hier ein anderes Konstrukt abgebildet wird, als zuvor. Bei Auswertung würden wahrscheinlich Eingaben aus veraltetem Item hinsichtlich vorliegender Niereninsuffizienz aggregiert werden. | Test ist nicht erfolgt |
| 17.03.2025 | v0.2.8 | MvB | ret_ip_klasse_labor | Initiale Version stillgelegt (@HIDDEN), da sich betreffende Interpolarklassen geändert hat. | Test ist nicht erfolgt |
| 17.03.2025 | v0.2.8 | MvB | ret_ip_klasse_01 | Neue Version von <strong>ret_ip_klasse</strong> mit Ausprägungen:<br> 1, Drug-Drug <br> 2, Drug-Disease <br> 3, Drug-Niereninsuffizienz | Test ist nicht erfolgt |
| 17.03.2025 | v0.2.8 | MvB | ret_ip_klasse | Initiale Version stillgelegt (@HIDDEN), da sich die Ausprägung der Interpolarklassen geändert hat. | Test ist nicht erfolgt |
| 17.03.2025 | v0.2.8 | MvB | mrp_ip_klasse_nieren_insuf | Neue Version von <strong>mrp_ip_klasse_labor</strong> mit Ausprägungen: <br> 1, 60-89 ml/min/1,73m²<br> 2, 45-59 ml/min/1,73m² <br> 3, 30-44 ml/min/1,73m² <br> 4, 15-29 ml/min/1,73m² <br> 5, <15 ml/min/1,73m² und/oder Nierenersatzverfahren. <br> Es wurde eine neuen Variable gewählt, da hier ein anderes Konstrukt abgebildet wird, als zuvor. Bei Auswertung würden wahrscheinlich Eingaben aus veraltetem Item hinsichtlich vorliegender Niereninsuffizienz aggregiert werden. | Test ist nicht erfolgt |
| 17.03.2025 | v0.2.8 | MvB | mrp_ip_klasse_labor | initiale Version stillgelegt (@HIDDEN), da sich betreffende Interpolarklassen geändert hat | Test ist nicht erfolgt |
| 17.03.2025 | v0.2.8  | MvB | mrp_ip_klasse_01 | neue Version von <em>mrp_ip_klasse</em> mit Ausprägungen:<br> 1, Drug-Drug <br> 2, Drug-Disease <br> 3, Drug-Niereninsuffizienz | Test ist nicht erfolgt |
| 17.03.2025 | v0.2.8 | MvB | mrp_ip_klasse | Initiale Version stillgelegt (@HIDDEN), da sich die Ausprägung der Interpolarklassen geändert hat. | Test ist nicht erfolgt |
| Nov 2024 | v0.2.5  | MvB | meda_schwanger_mo | Neue Version von <strong>fall_schwanger_mo</strong>,<br>  Konstrukt soll zeitlich besser eingeordnet werden, Zeitpunkt betreffender Medikationsanalyse,<br>  Daten von <strong>fall_schwanger_mo</strong> auf <strong>meda_schwanger_mo</strong> migrieren | Test ist nicht erfolgt |
| Nov 2024 | v0.2.5  | MvB | meda_nieren_insuf_dialysev | Neue Version von <strong>fall_nieren_insuf_dialysev</strong> ,<br>  Konstrukt soll zeitlich besser eingeordnet werden, Zeitpunkt betreffender Medikationsanalyse,<br>  Daten von <strong>fall_nieren_insuf_dialysev</strong> auf <strong>meda_nieren_insuf_dialysev</strong> migrieren | Test ist nicht erfolgt |
| Nov 2024 | v0.2.5  | MvB | meda_nieren_insuf_chron | Neue Version von <strong>fall_nieren_insuf_chron</strong>,<br>  Konstrukt soll zeitlich besser eingeordnet werden, Zeitpunkt betreffender Medikationsanalyse,<br>  Daten von <strong>fall_nieren_insuf_chron</strong> auf <strong>meda_nieren_insuf_chron</strong> migrieren | Test ist nicht erfolgt |
| Nov 2024 | v0.2.5  | MvB | meda_leber_insuf_ausmass | Neue Version von <strong>fall_leber_insuf_ausmass</strong>,<br>  Konstrukt soll zeitlich besser eingeordnet werden, Zeitpunkt betreffender Medikationsanalyse,<br>  Daten von <strong>fall_leber_insuf_ausmass</strong> auf <strong>meda_leber_insuf_ausmass</strong> migrieren | Test ist nicht erfolgt |
| Nov 2024 | v0.2.5  | MvB | meda_leber_insuf | Neue Version von <strong>fall_leber_insuf</strong>,<br> Konstrukt soll zeitlich besser eingeordnet werden,<br> Zeitpunkt betreffender Medikationsanalyse, <br> Daten von <strong>fall_leber_insuf</strong> auf <strong>meda_leber_insuf</strong> migrieren | Test ist nicht erfolgt |
| 30.09.2024 | v0.2.5 | MvB | alle Felder | Initiale Version | Test ist erfolgt |
