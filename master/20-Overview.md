---
document_id: university_control_and_automation_engineering_de:_index
series_id: university_control_and_automation_engineering_de:_index
series_part: 2
document_version: 1.0.5
created: '2026-11-29'
updated: '2026-11-29'
title: Kursübersicht – Regelungs- und Automatisierungstechnik
author: Stephan Kühn
document_type: Übersicht
project_name: Learning Courses
course: Regelungs- und Automatisierungstechnik
language: de
group: Kursbegleitung
study_level: Hochschulniveau
study_role: Orientierung
categories:
- Bildung/Lernkurse
- Hochschule/Regelungs- und Automatisierungstechnik
keywords:
- Regelungs- und Automatisierungstechnik
website: https://monowlith.com
github: https://github.com/monowlith-com/learning-courses-university-control-and-automation-engineering-de
license: CC BY-NC-SA 4.0 International
---

# Kursübersicht – Regelungs- und Automatisierungstechnik {#kurseinstieg}

Der Kurs richtet sich an Studierende und Selbstlernende mit Hochschulgrundlagen in Analysis, linearer Algebra, Differentialgleichungen, Physik und Programmierung. Er umfasst 114 Lektionen in 20 Modulen auf Bachelor-Niveau mit ausgewählten Master-Vertiefungen. Ziel ist, dynamische Modelle herzuleiten, Steuerungen und Regelkreise zu analysieren und Entwürfe anhand von nachvollziehbaren Modelltests zu beurteilen. Die Zahlenbeispiele sind didaktische Modelle, keine realen Inbetriebnahmeparameter. Der Kurs ist kein akkreditierter Studiengang.

## Module und Lernziele {#S1}

### M1 – Grundlagen {#M1}

**Lernziel:** Steuerung, Rückkopplung und Gütemaße unterscheiden; Modellgrenzen festlegen.

**Voraussetzungen:** Analysis, Physik, Einheiten

- [M1-L1 – Steuerung und Regelung](30-M01-L01.md)
- [M1-L2 – Signalfluss und Störungen](30-M01-L02.md)
- [M1-L3 – Anforderungen und Fehlermaße](30-M01-L03.md)
- [M1-L4 – Einheiten und Modellgrenzen](30-M01-L04.md)

### M2 – Dynamische Modellierung {#M2}

**Lernziel:** Bilanzmodelle aufstellen, linearisieren und PT1-/PT2-Antworten prüfen.

**Voraussetzungen:** M1, Differentialgleichungen

- [M2-L1 – Bilanzgleichungen](30-M02-L01.md)
- [M2-L2 – PT1-Systeme und Zeitkonstante](30-M02-L02.md)
- [M2-L3 – PT2-Systeme und Dämpfung](30-M02-L03.md)
- [M2-L4 – Linearisierung am Arbeitspunkt](30-M02-L04.md)
- [M2-L5 – Totzeit und Verzögerung](30-M02-L05.md)
- [M2-L6 – Modellvalidierung](30-M02-L06.md)

### M3 – Laplace und Übertragungsfunktionen {#M3}

**Lernziel:** Dynamik in den Laplace-Bereich überführen und aus Polen/Nullstellen Antworten ableiten.

**Voraussetzungen:** M2, komplexe Zahlen

- [M3-L1 – Laplace-Transformation](30-M03-L01.md)
- [M3-L2 – Pole und Nullstellen](30-M03-L02.md)
- [M3-L3 – Blockalgebra](30-M03-L03.md)
- [M3-L4 – Sprungantwort und Anfangswert](30-M03-L04.md)
- [M3-L5 – Endwertsatz und Grenzfälle](30-M03-L05.md)

### M4 – Stabilität und Frequenzgang {#M4}

**Lernziel:** Stabilität mit algebraischen und frequenzbasierten Verfahren bewerten.

**Voraussetzungen:** M3

- [M4-L1 – BIBO-Stabilität und interne Stabilität](30-M04-L01.md)
- [M4-L2 – Routh-Hurwitz-Kriterium](30-M04-L02.md)
- [M4-L3 – Bode-Diagramm](30-M04-L03.md)
- [M4-L4 – Nyquist-Kriterium](30-M04-L04.md)
- [M4-L5 – Verstärkungs- und Phasenreserve](30-M04-L05.md)
- [M4-L6 – Wurzelortskurve](30-M04-L06.md)

### M5 – Klassischer Reglerentwurf {#M5}

**Lernziel:** P-, PI-, PID- und Kompensationsstrukturen modellieren; Führungs-, Stör- und Stellverhalten vergleichen.

**Voraussetzungen:** M2–M4

- [M5-L1 – Proportionalregler](30-M05-L01.md)
- [M5-L2 – Integralwirkung und PI-Regler](30-M05-L02.md)
- [M5-L3 – PID und gefilterte Ableitung](30-M05-L03.md)
- [M5-L4 – Sättigung und Anti-Windup](30-M05-L04.md)
- [M5-L5 – Vorsteuerung und Störgrößenaufschaltung](30-M05-L05.md)
- [M5-L6 – Kaskadenregelung](30-M05-L06.md)
- [M5-L7 – PI-Entwurf durch Koeffizientenvergleich](30-M05-L07.md)
- [M5-L8 – Phasenvorlauf und Frequenzentwurf](30-M05-L08.md)
- [M5-L9 – Phasenrücklauf und stationäre Genauigkeit](30-M05-L09.md)
- [M5-L10 – Zweifreiheitsgrad-Regelung und Sollwertgewichtung](30-M05-L10.md)
- [M5-L11 – Störgrößenaufschaltung bei Modellfehlern](30-M05-L11.md)

### M6 – Sensorik und Aktorik {#M6}

**Lernziel:** Messketten, Unsicherheit, Filterung und begrenzte Aktordynamik beurteilen.

**Voraussetzungen:** M1–M2, Statistikgrundlagen

- [M6-L1 – Messketten und Kalibrierung](30-M06-L01.md)
- [M6-L2 – Messrauschen und Filterung](30-M06-L02.md)
- [M6-L3 – Aktorgrenzen und Stellrate](30-M06-L03.md)
- [M6-L4 – Antriebe als dynamische Teilsysteme](30-M06-L04.md)
- [M6-L5 – Messunsicherheit und Fehlerfortpflanzung](30-M06-L05.md)

### M7 – Digitale Regelung {#M7}

**Lernziel:** Abtastmodelle herleiten, diskrete Pole bewerten und numerische Grenzen erklären.

**Voraussetzungen:** M2–M5

- [M7-L1 – Abtastung und Aliasing](30-M07-L01.md)
- [M7-L2 – Diskrete Modelle mit Halteglied](30-M07-L02.md)
- [M7-L3 – z-Transformation und Differenzengleichungen](30-M07-L03.md)
- [M7-L4 – Diskretisierung: Euler und exakte Abbildung](30-M07-L04.md)
- [M7-L5 – Stabilität in der z-Ebene](30-M07-L05.md)
- [M7-L6 – Rechenverzögerung und Jitter](30-M07-L06.md)
- [M7-L7 – Quantisierung und Auflösung](30-M07-L07.md)

### M8 – Zustandsraum {#M8}

**Lernziel:** Zustandsmodelle analysieren und Rückführung sowie Beobachter entwerfen.

**Voraussetzungen:** M2–M4, lineare Algebra

- [M8-L1 – Zustandsraummodelle](30-M08-L01.md)
- [M8-L2 – Steuerbarkeit und Beobachtbarkeit](30-M08-L02.md)
- [M8-L3 – Eigenwerte und freie Zustandsbewegung](30-M08-L03.md)
- [M8-L4 – Zustandsrückführung und Polvorgabe](30-M08-L04.md)
- [M8-L5 – Zustandsbeobachter](30-M08-L05.md)
- [M8-L6 – Separationsprinzip](30-M08-L06.md)

### M9 – Ereignisdiskrete Steuerung {#M9}

**Lernziel:** Ereignislogik mit Automaten und Petri-Netzen darstellen und Erreichbarkeit untersuchen.

**Voraussetzungen:** M1, Boolesche Algebra

- [M9-L1 – Endliche Automaten und Ereignisse](30-M09-L01.md)
- [M9-L2 – Petri-Netze und Ressourcen](30-M09-L02.md)
- [M9-L3 – Boolesche Logik und Wahrheitstabellen](30-M09-L03.md)
- [M9-L4 – Ablaufketten und Übergangsbedingungen](30-M09-L04.md)
- [M9-L5 – Erreichbarkeit und Deadlocks](30-M09-L05.md)

### M10 – SPS und industrielle Software {#M10}

**Lernziel:** Virtuelle SPS-Zyklen, Programmbausteine und Schrittketten testen.

**Voraussetzungen:** M9, Programmiergrundlagen

- [M10-L1 – SPS-Zyklus und Prozessabbild](30-M10-L01.md)
- [M10-L2 – Ein-/Ausgänge und Datentypen](30-M10-L02.md)
- [M10-L3 – Strukturierter Text](30-M10-L03.md)
- [M10-L4 – Funktionen und Funktionsbausteine](30-M10-L04.md)
- [M10-L5 – Sequenztests und Grenzwerte](30-M10-L05.md)
- [M10-L6 – SFC-Ablaufmodell und Schritttests](30-M10-L06.md)

### M11 – Industrielle Kommunikation {#M11}

**Lernziel:** Kommunikationsmodelle, Zeitbudgets, Datenqualität und Diagnose unterscheiden.

**Voraussetzungen:** M6–M7, M10

- [M11-L1 – OPC UA und Informationsmodelle](30-M11-L01.md)
- [M11-L2 – Feldbus und zyklischer Datenaustausch](30-M11-L02.md)
- [M11-L3 – Echtzeit-Ethernet und Zeitbudgets](30-M11-L03.md)
- [M11-L4 – Zeitstempel und Datenqualität](30-M11-L04.md)
- [M11-L5 – Netzwerkdiagnose und Segmentierung](30-M11-L05.md)
- [M11-L6 – Ende-zu-Ende-Latenz und veraltete Daten](30-M11-L06.md)

### M12 – Prozessautomation {#M12}

**Lernziel:** Prozessmodelle, Kopplung, Betriebsarten und Überwachungslogik im Modell prüfen.

**Voraussetzungen:** M2, M5–M6, M9–M11

- [M12-L1 – Prozessautomation und Betriebsarten](30-M12-L01.md)
- [M12-L2 – Fließbilder und Prozessgrenzen](30-M12-L02.md)
- [M12-L3 – Prozessdynamik und gekoppelte Speicher](30-M12-L03.md)
- [M12-L4 – Alarmierung und Überwachung](30-M12-L04.md)
- [M12-L5 – Mehrgrößenkopplung im Prozess](30-M12-L05.md)
- [M12-L6 – Überwachungslogik und Zustandsindikatoren](30-M12-L06.md)
- [M12-L7 – Kopplung von Regelung und Betriebsarten im Modell](30-M12-L07.md)

### M13 – Systemidentifikation {#M13}

**Lernziel:** Identifizierbarkeit, Parameterschätzung, Residuen und unabhängige Validierung verbinden.

**Voraussetzungen:** M2, M7–M8, Statistik

- [M13-L1 – Parameterschätzung mit kleinsten Quadraten](30-M13-L01.md)
- [M13-L2 – Versuchsplanung und Identifizierbarkeit](30-M13-L02.md)
- [M13-L3 – ARX-Modelle und Vorhersage](30-M13-L03.md)
- [M13-L4 – Residuen und unabhängige Validierung](30-M13-L04.md)
- [M13-L5 – Parameterunsicherheit und Prognosegrenzen](30-M13-L05.md)

### M14 – Optimale und stochastische Regelung {#M14}

**Lernziel:** Quadratische Optimierung, Riccati-Gleichung und stochastische Schätzung anwenden.

**Voraussetzungen:** M8, lineare Algebra, Wahrscheinlichkeit

- [M14-L1 – Lineare quadratische Regelung (LQR)](30-M14-L01.md)
- [M14-L2 – Riccati-Gleichung und stabilisierende Lösung](30-M14-L02.md)
- [M14-L3 – Kalman-Filter und Messkorrektur](30-M14-L03.md)
- [M14-L4 – LQG und Trennung von Entwurf und Schätzung](30-M14-L04.md)
- [M14-L5 – Endlicher Horizont und dynamische Programmierung](30-M14-L05.md)

### M15 – Mehrgrößen- und robuste Regelung {#M15}

**Lernziel:** Kopplung und Modellunsicherheit anhand von Sensitivität, RGA und Small Gain bewerten.

**Voraussetzungen:** M4, M8, M14

- [M15-L1 – Mehrgrößensysteme und Kopplung](30-M15-L01.md)
- [M15-L2 – Sensitivitätsmatrizen und singuläre Werte](30-M15-L02.md)
- [M15-L3 – Relative Gain Array und Paarung](30-M15-L03.md)
- [M15-L4 – Modellunsicherheit und Small-Gain-Kriterium](30-M15-L04.md)
- [M15-L5 – H-infinity-Regelung und gewichtete Güte](30-M15-L05.md)

### M16 – Nichtlineare Regelung {#M16}

**Lernziel:** Nichtlineare Gleichgewichte, Stabilitätsfunktionen und Phasenporträts untersuchen.

**Voraussetzungen:** M2, M4, M8

- [M16-L1 – Lyapunov-Stabilität](30-M16-L01.md)
- [M16-L2 – Gleichgewichte und lokale Linearisierung](30-M16-L02.md)
- [M16-L3 – Phasenebene und Trajektorien](30-M16-L03.md)
- [M16-L4 – Feedback-Linearisierung im Modell](30-M16-L04.md)
- [M16-L5 – Sliding Mode und Umschaltgrenzen](30-M16-L05.md)

### M17 – Modellprädiktive Regelung {#M17}

**Lernziel:** Beschränkte Optimierungsprobleme für MPC formulieren und Machbarkeit prüfen.

**Voraussetzungen:** M7–M8, M14

- [M17-L1 – Modellprädiktive Regelung und Horizont](30-M17-L01.md)
- [M17-L2 – Zielfunktion und Gewichtung im MPC](30-M17-L02.md)
- [M17-L3 – Harte und weiche Nebenbedingungen](30-M17-L03.md)
- [M17-L4 – Zurückweichender Horizont und Zustandskorrektur](30-M17-L04.md)
- [M17-L5 – Machbarkeit, Endbedingungen und MPC-Grenzen](30-M17-L05.md)

### M18 – Fortgeschrittene Systemmodelle {#M18}

**Lernziel:** Hybride, räumliche und datenbasierte Modellklassen samt Gültigkeitsgrenzen vergleichen.

**Voraussetzungen:** M9, M13, M16

- [M18-L1 – Hybride Modelle](30-M18-L01.md)
- [M18-L2 – Verteilt-parametrische Systeme und Diskretisierung](30-M18-L02.md)
- [M18-L3 – Datenbasierte Modelle und Extrapolation](30-M18-L03.md)
- [M18-L4 – Digitale Zwillinge und Modellabgleich](30-M18-L04.md)

### M19 – Verifikation, Sicherheit und Betrieb {#M19}

**Lernziel:** Verifikation, Validierung, Fehlerdiagnose und Schutzkonzepte voneinander abgrenzen.

**Voraussetzungen:** M6, M9–M12

- [M19-L1 – Verifikation, Validierung und Sicherheitsgrenzen](30-M19-L01.md)
- [M19-L2 – Teststrategie und Hardware-in-the-Loop-Konzept](30-M19-L02.md)
- [M19-L3 – Fehlerdiagnose und Residuenlogik](30-M19-L03.md)
- [M19-L4 – Funktionale Sicherheit und Änderungsmanagement](30-M19-L04.md)
- [M19-L5 – OT-Cybersicherheit und Schutzschichten](30-M19-L05.md)

### M20 – Simulationsprojekte {#M20}

**Lernziel:** Modellprojekte nachvollziehbar simulieren, gegen Referenzen testen und dokumentieren.

**Voraussetzungen:** M1–M19 je nach Projekt

- [M20-L1 – Simulationsprojekt: Tankmodell](30-M20-L01.md)
- [M20-L2 – Simulationsprojekt: Temperaturmodell](30-M20-L02.md)
- [M20-L3 – Simulationsprojekt: Motor und Laststörung](30-M20-L03.md)
- [M20-L4 – Simulationsprojekt: Ablaufsteuerung und Zustandsprüfung](30-M20-L04.md)
- [M20-L5 – Simulationsprojekt: beschränkter MPC-Schritt](30-M20-L05.md)
- [M20-L6 – Simulationsprojekt: Ergebnisbericht und Reproduzierbarkeit](30-M20-L06.md)

## Lernweg und Quellen {#S2}

- [Lernweg](50-Study-Path.md)
- [Quellen](60-Sources.md)
