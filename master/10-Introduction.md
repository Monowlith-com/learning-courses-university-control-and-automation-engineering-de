---
document_id: university_control_and_automation_engineering_de:introduction
series_id: university_control_and_automation_engineering_de:_index
series_part: 1
document_version: 1.0.5
created: '2026-11-29'
updated: "2026-12-02"
title: Einführung – Regelungs- und Automatisierungstechnik
author: Stephan Kühn
document_type: Einführung
project_name: Learning Courses
course: Regelungs- und Automatisierungstechnik
language: de
group: Kursbegleitung
study_level: Hochschulniveau
study_role: Einstieg
categories:
- Bildung/Lernkurse
- Hochschule/Regelungs- und Automatisierungstechnik
keywords:
- Regelungs- und Automatisierungstechnik
website: https://monowlith.com
github: https://github.com/monowlith-com/learning-courses-university-control-and-automation-engineering-de
license: CC BY-NC-SA 4.0 International
---

# Einführung – Regelungs- und Automatisierungstechnik {#einleitung}

Die Regelungstechnik untersucht, wie sich das zeitliche Verhalten technischer Systeme durch gezielte Eingriffe beeinflussen lässt. Bei einer Regelung wird eine gemessene oder geschätzte Ausgangsgröße mit einem gewünschten Verhalten verglichen; aus diesem Unterschied wird die Stellwirkung bestimmt. Eine Steuerung legt Eingriffe dagegen fest, ohne die jeweils gesteuerte Größe in einem geschlossenen Regelkreis zurückzuführen. Die Automatisierungstechnik verbindet beide Prinzipien mit der Messung, der rechnergestützten Verarbeitung von Informationen und der Organisation von Abläufen.

## Fachliche Abgrenzung und Grenzen {#S1}

Das Fachgebiet reicht von einem einzelnen Regelkreis bis zur Koordination vieler technischer Teilsysteme. Eine Temperaturregelung behandelt etwa die Frage, wie ein Prozess trotz wechselnder Wärmeverluste seinem Sollwert folgt. Eine Ablaufsteuerung entscheidet hingegen, unter welchen logischen Bedingungen ein Prozessschritt endet und der nächste beginnt. Die Verbindung beider Ebenen erfordert definierte Schnittstellen und eine klare Trennung von normalen Betriebsfunktionen und unabhängigen Schutzfunktionen. Modelle und Lehrsimulationen sind keine Freigabe für eine reale Anlage.

## Bedeutung und Relevanz {#S2}

Technische Prozesse reagieren nicht unmittelbar und nicht immer auf vorhersehbare Weise. Materialeigenschaften, äußere Einflüsse und Messfehler können von den Annahmen eines Entwurfs abweichen. Das Fach stellt Methoden bereit, um solche Abweichungen zu untersuchen und ein gewünschtes Verhalten unter ausdrücklich benannten Bedingungen zu erreichen. Dazu gehören neben Genauigkeit und Reaktionsgeschwindigkeit auch der Stellaufwand, der Energiebedarf und die Zuverlässigkeit der Informationsverarbeitung. Diese Ziele können einander widersprechen: Ein sehr aggressiver Regler kann etwa stärkere Stellbewegungen und eine größere Empfindlichkeit gegenüber Messrauschen verursachen.

## Zentrale Fragestellungen {#S3}

Wie lässt sich feststellen, ob ein dynamisches System nach einer Störung wieder zu einem gewünschten Zustand zurückkehrt? Welche Eigenschaften der Strecke sind dafür aus Messdaten überhaupt erkennbar? Wie können Eingriffe berechnet werden, wenn Messungen verzögert eintreffen und die Stellwirkung begrenzt ist? Bei automatisierten Abläufen kommt die Frage hinzu, ob zulässige Zustände und Übergänge vollständig beschrieben sind und unerwünschte Blockaden vermieden werden. Die Antworten hängen von den Modellannahmen ab; ein erfolgreiches Einzelbeispiel ist noch kein allgemeiner Nachweis.

## Grundlagen und Teilgebiete {#S4}

Ausgangspunkt ist das dynamische System mit Eingängen, Ausgängen und inneren Zuständen. Differentialgleichungen beschreiben kontinuierliche Änderungen, Differenzengleichungen zeitdiskrete Vorgänge. Übertragungsfunktionen und Frequenzgänge ermöglichen eine Untersuchung linearer Systeme; Zustandsmodelle beziehen auch innere Größen ein. Rückkopplung verändert das Verhalten des Gesamtsystems, während Vorsteuerung bekannte Einflüsse modellbasiert berücksichtigt. Stabilität, Steuerbarkeit und Beobachtbarkeit sind dabei unterschiedliche Eigenschaften. Optimale, robuste und prädiktive Regelung ergänzen diese Konzepte um Gütemaße, Unsicherheit und Nebenbedingungen. Für ereignisdiskrete Systeme sind statt kontinuierlicher Verläufe vor allem logische Zustände und Übergänge maßgeblich.

## Methoden und Denkweisen {#S5}

Ein Entwurf beginnt mit einer Systemgrenze und überprüfbaren Anforderungen. Physikalische Bilanzen oder Messdaten liefern ein Modell, dessen Gültigkeitsbereich ausdrücklich angegeben wird. Anschließend werden die Systemdynamik analysiert, eine Steuerungs- oder Regelungsstruktur entworfen und ihre Folgen rechnerisch untersucht. Simulationen zeigen das Verhalten in ausgewählten Szenarien; unabhängige Validierungsdaten helfen, Modellfehler zu erkennen. Tests von Grenzfällen und Störungen sind nötig, weil eine einzelne gute Sollwertantwort beispielsweise nichts über alle inneren Zustände aussagt. Die Ergebnisse werden anhand der ursprünglichen Anforderungen beurteilt und dokumentiert.

## Anwendungen {#S6}

In der Verfahrenstechnik beeinflussen Regler etwa Temperatur, Druck, Durchfluss und Füllstand. Bei elektrischen Antrieben geht es um Drehzahl und Drehmoment, in der Gebäudetechnik um thermische Prozesse. Produktionsanlagen verbinden die kontinuierliche Regelung einzelner Aggregate mit ereignisgesteuerten Arbeitsfolgen. Auch autonome technische Systeme nutzen Zustandsmodelle und Rückkopplung. In allen Fällen müssen Messgröße, Stellgröße und Prozessgrenzen zum jeweiligen Problem passen; eine in einem Modell brauchbare Lösung lässt sich nicht ohne Prüfung auf ein anderes übertragen.

## Beziehungen zu Nachbardisziplinen {#S7}

Mathematik stellt Werkzeuge für Dynamik, Stabilität und Optimierung bereit. Physik und Ingenieurwissenschaften liefern die Modelle von Energie-, Stoff- und Bewegungsprozessen. Elektrotechnik und Embedded Systems befassen sich unter anderem mit Messschaltungen, Mikrocontrollern und Antrieben; Informatik trägt Softwareentwurf, Kommunikation und formale Zustandsbeschreibungen bei. Robotik nutzt die Regelungstechnik, behandelt darüber hinaus aber beispielsweise Kinematik, Wahrnehmung und Bewegungsplanung. Hier steht die Analyse und Gestaltung dynamischer Systeme und automatisierter Abläufe im Mittelpunkt, nicht der vollständige Entwurf dieser Nachbardisziplinen.

## Vernetzte und modellbasierte Systeme {#S8}

Mit verteilten Sensoren, Steuerungen und Rechenkomponenten werden auch Kommunikationsverzögerungen, Datenqualität und die Abstimmung zwischen Teilsystemen relevant. Modellprädiktive Methoden untersuchen mögliche zukünftige Verläufe unter Nebenbedingungen; sie hängen von der Modellgüte und der verfügbaren Rechenzeit ab. Vernetzte Betriebsumgebungen erfordern außerdem eine eigenständige Betrachtung der OT-Sicherheit. Eine fachlich gute Regelstrategie allein ersetzt weder die Absicherung der Kommunikation noch die Prüfung der funktionalen Sicherheit.

## Ausblick {#S9}

Regelungs- und Automatisierungstechnik verbindet somit die Beschreibung eines Prozesses, die Entscheidung über Eingriffe und die Prüfung ihrer Auswirkungen. Ein tragfähiges Ergebnis entsteht aus dem Zusammenspiel von Modell, Rückkopplung, Informationsverarbeitung und Nachweis der Modellgrenzen. Die [Kursübersicht](20-Overview.md) ordnet die dafür benötigten Grundlagen und Vertiefungen in einen Lernweg ein.

## Quellen {#S10}

- [BTU Cottbus-Senftenberg – Modul 36203: Grundzüge der Regelungs- und Automatisierungstechnik](https://www.b-tu.de/modul/36203) · Lernziele/Inhalte; curriculare Einordnung, keine Einzelbelegprüfung der Herleitung · Zuletzt abgerufen: 2026-11-29
- [TH Bingen – Automation and Control Engineering](https://www.th-bingen.de/studium/bachelor/automation-and-control-engineering) · Studiengang im Detail; curriculare Einordnung · Zuletzt abgerufen: 2026-11-29
- [TU Dresden – Mechatronics](https://tu-dresden.de/ing/elektrotechnik/rst/studium/studiengaenge-neu/mechatronik) · MT-12 13 01, MT-M04-G; curriculare Einordnung · Zuletzt abgerufen: 2026-11-29
- [KIT – DPE Lehrangebote](https://www.mvm.kit.edu/7130.php) · Bachelor-/Masterstudium; curriculare Einordnung · Zuletzt abgerufen: 2026-11-29
- [Lucia / Fiedler – Basics of model predictive control](https://www.do-mpc.com/en/latest/theory_mpc.html) · Basics of model predictive control; Horizont, Nebenbedingungen und Wiederoptimierung · Zuletzt abgerufen: 2026-12-02
- [NIST SP 800-82 Rev. 3 – Guide to Operational Technology Security](https://csrc.nist.gov/pubs/sp/800/82/r3/final) · Final, 28.09.2023; Rev. 4 am Abrufdatum nur Entwurf; Überblick, keine Normfreigabe · Zuletzt abgerufen: 2026-11-29
