# Einführung/Zielbestimmung

In einem professionellen Rechnezentrumsbetrieb ist es heutzutage unerlässlich, einen genauen Überlick über die eingesetzte Hard- und Software zu haben, um z.B. aktuelle Anforderungen durch die IT-Compliance und IT-Governance eines Unternehmens erfüllen zu können. Dabei sind zum einem unterschiedliche Hardware sowie Betriebssysteme und Software als auch Metainformationen wie z.B. Lieferdatum, Ablauf der Garantie usw. zu berücksichtigen. Zur Senkung des Fehlerquotienten bei der Erfassung der Daten wird hierbei auf eine manuelle Eingabe der Daten verzichtet, d.h. die benötigten Daten werden automatisiert erfasst. Dazu werden auf den zu inventarisierenden Systemen Agenten installiert die zum einen das System scannen als auch die dort hinterlegten Metainformationen (wie oben beschrieben) zusätzlich erfassen. Die gesammelten Informationen werden verschlüsselt an einen Inventarisierungsserver übertragen. Über ein Front-End ist es nun möglich, Fragen wie z.B."wieviele SuSe Lizenzen sind im Einsatz?" oder "Wie ist der Patchstand der Windows 2012 Server?" auf Basis der gesammelten Daten zu beantworten.

# Produkteinsatz

* Hier kommen die Angaben aus dem VS-ONLINE-Schreibblock rein

# Produktdetails

## Funktionale Anforderungen
* Inventarisierung der gesamten Hard- und Software des Rechenzentrums (Server, Switche, Router, Firewalls, Appliances, VMWare, SAN, etc.)
* weitestgehende Automatisierung bei der Datenerhebung, Mindestmaß an manuellen Angaben (z.B. Lieferdatum, Support-Laufzeit, etc.)
* Erfassung der Blade-Enclosures, Server-Schränke, RZ-Räume
* Such-Funktion z.B. nach den installierten Versionen einer bestimmten Software, um bei Bugs in der Software evaluieren zu können, welcher Server betroffen ist. Alle Datenbestände sollen durchsuchbar sein.
* Reporting-Funktionalität: Jeder Benutzer soll selbständig dazu in der Lage sein, von ihm benötigte Reports zusammen zu stellen und diese per PDF, XLS, CSV oder JSON exportieren oder per Email versenden zu können. Dies soll auch mit Hilfe eines Schedulers möglich sein, z.B. "Sende mir Drei Monate vor Ablauf der Garantie einen Report, in dem alle Server aufgeführt sind, deren Garantie ausläuft."
* Verknüpfung der vorhandenen Informationen in einer Ansicht, z.B. Welcher Server steckt in welchem Enclosure, in welchem Schrank, in welchem RZ-Raum, welches SAN ist angeschlossen und an welchem Switch befindet sich der Server? Welche Server sind am Switch XYZ angeschlossen? Welche Gastsysteme laufen aktuell auf dem VMWare-Host XYZ? Diese Views sollen frei definierbar durch den Anwender sein.

## Nichtfunktionale Anforderungen
* Durch ein responsives Design soll es möglich sein, von allen Devices auf das Inventarisierungssystem zugreifen zu können.
* Bei der Erstellung des Systems ist sehr auf die Sicherheit nach aktuellem Kenntnisstand zum Zeitpunkt der Implementierung des Systems zu achten, da das System später Daten enhalten wird, die für einen potentiellen Angreifer von Interesse sein würden.
* Das System soll zukunftssicher sein, d.h. modular und generisch aufgebaut sein. Zukünftige Anfoderungen sollen per Modul nachgerüstet werden können.
* Es soll eine Web-Schnittstelle vorhanden sein, die die gesamte Funktionalität des Web-Frontends zur Verfügung stellt. Dies soll den Automatisierungsgrad des gesamten Rechenzentrums erhöhen.

## Technische Grundlagen
Das System soll den folgenden technische Grundlagen entsprechen:
* Das Configmanagement-Tool puppet bzw. dessen Erweiterung facter ist als Grundlage für die Server-Inventarisierung zu verwenden
* Die Übertragung der Inventarisierungsdaten soll verschlüsselt zum Server erfolgen (SSL)
* Bei dem Frontend, über das die Benutzer später zugreifen werden, handelt es sich um Webfrontend (browserbasierter Zugriff), ein FAT-Client ist aufgrund der Heterogenität der Client-Systeme der Benutzer nicht gewünscht.


# Qualitätsanforderungen
* Das System soll einen sehr hohen Automatisierungsgrad aufweisen
* Die zuverlässige Funktionalität ist durch entsprechende Testreihen sicherzustellen
* Usability soll sich weitgehend selbst erschliessen, Schulungen sollten nicht notwendig sein



