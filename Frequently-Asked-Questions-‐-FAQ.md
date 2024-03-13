# Frequently Asked Questions - FAQ

## Allgemeine Fragen

### Welche Medication Ressourcen sind verpflichtend?

Um in Echtzeit eine Aussage darüber treffen können, welche Medikamente einen Patienten zu einem bestimmten Zeitpunkt gegeben wurden, wird die Information der aktuellen Verordnungen eines Falles benötigt. Im MII-Kerndatensatz wird die Verordnung über die Ressource MedicationRequest abgebildet. Daher ist für die Befüllung der in Zukunft verordneten Medikamente die Ressource `Medication` als auch die `MedicationRequest` relevant. 

### Werden die Namen der Patienten in der Ressource Patient benötigt?

Die Angabe des Namens in der `Patient` Ressource ist unbedingt notwendig, da dieser im Frontend (in der Referenzimplementierung Redcap) für die Stationsapother/innen angezeigt werden soll, um eine Zuordnung der Patienten zu gewährleisten. Die Daten verlassen nicht die klinische Domäne.

## Technische Fragen