Die Ports der verschiedenen Entwicklungsinstanzen werden in [R-cdstoolchain/StartDebugCDSToolChain.R#L41](https://github.com/medizininformatik-initiative/INTERPOLAR/blob/66a54940267aa7fc21cf9263d0a9bab51ab7ac78/R-cdstoolchain/StartDebugCDSToolChain.R#L41) konfiguriert und sind in dieser Tabelle dargestellt.

Instanz / Ordner | Verwendung | Port CDS_HUB_DB | Port REDCap | Port pgadmin | Port Blaze-DIC
-- | -- | -- | -- | -- | -- 
INTERPOLAR | TOP-Framework Tests | 15433 | 8093 | 8093 | 8080
INTERPOLAR_dev_db | Datenbank-Entwicklung + Tests | 15432 | 8082 | 8089 | -
INTERPOLAR_dev_r | R-Entwicklung + Tests | 25432 | 28082 | 28089 | -
INTERPOLAR_dev_r_4 | R-Entwicklung + Tests | 45432 | 48082 | 48089 | -
INTERPOLAR_dev_r_5 | R-Entwicklung + Tests | 55432 | 58082 | 58089 | -
INTERPOLAR_dev_r_6 | R-Entwicklung + Tests | 25436 | 28087 | 28086 | -
INTERPOLAR_dev_reports | Reporting Entwicklung + Tests | 35432 | 8091 | 8092 | -
INTERPOLAR_dev_reports_superset | Superset-Reporting Entwicklung + Tests* | - | - | - | -

* Superset hat eine Reihe von Diensten, die folgende Ports verwenden: 80, 6379, 5432, 8088, 8080, 9000