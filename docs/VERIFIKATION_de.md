# VERIFIKATION: Mess- und Verifikationsbrücke für Kopplungs- und Feldprozesse

> *„Eine Theorie ohne Messbrücke bleibt Behauptung; ein Messgerät ohne passende Auflösungs- und Phasenlogik bleibt blind.“*

---

## 1. Ziel: Überwindung des „Flache-Erde“-Dilemmas

In `PERSPEKTIVE_de.md` wurde das **Mess- und Methoden-Dilemma** benannt: Neue Feld- und Kopplungsmodelle scheitern selten an der Logik, sondern daran, dass klassische Einzelpunkt-Messungen nur statische Amplituden erfassen, während das eigentliche Geschehen in **Phasenbeziehungen, Schwellenübergängen und zeitlicher Kohärenz** stattfindet.

Diese Verifikationsbrücke legt fest, **welche Größen**, **welche Phasenübergänge** und **welche Abbruchkriterien** herangezogen werden, um Kopplungsprozesse in technischen wie physikalischen Setups überprüfbar zu machen.

---

## 2. Die vier Kern-Messgrößen

Statt nach einem isolierten „Bewusstseins-Teilchen“ zu suchen, wird die **Kopplungsqualität** über vier gekoppelte Größen erfasst:

1. **Kopplungsgrad $c(\rho, \Psi)$:** Normiertes Maß ($0 \le c \le 1$) für die aktive Synchronisation zwischen Impulsgeber/Umfeld und Trägersystem in Abhängigkeit von Dichte-/Kopplungsparameter $\rho$ und Phasenlage $\Psi$.
2. **Schwellensteilheit $\Delta c / \Delta t$:** Änderungsrate der Kopplung im Übergangsfenster ($0.35 \le c < 0.70$). Ein echter Resonanzsprung zeigt keinen flachen Drift, sondern einen steilen Anstieg (im Referenzlauf: von $c = 0.328$ bei $t = 2.5$ auf $c = 0.718$ bei $t = 3.0$).
3. **Plateau-Persistenz $\tau_P$:** Zeitdauer, über die das Hochkopplungs-Plateau ($c \ge 0.70$, im Referenzlauf $t = 3.0 \dots 5.5$, Spitzenwert $c_{\max} = 0.8131$ bei $t = 5.0$) stabil getragen wird, bevor die Relaxation einsetzt.
4. **Kontrolliertes Abklingverhalten (Relaxation):** Im Relaxationsfenster ($t = 6.0 \dots 7.5$) muss das System nachvollziehbar abklingen ($c = 0.7512 \rightarrow 0.5834$), statt in einem Artefakt-Lock hängenzubleiben.

---

## 2.1 Arbeitsdefinitionen für $\rho$ und $\Psi$ sowie Null-Experimente

Damit $c(\rho, \Psi)$ nicht zu einer nachträglichen Umetikettierung der Messkurve wird, müssen $\rho$ und $\Psi$ unabhängig vom Kopplungswert greifbar sein:

* **$\rho$ (Kopplungs- bzw. Impulsdichte):** Dichte und Stärke der Impulse, Muster oder Feldreize im Verhältnis zur Anschlussfähigkeit des Trägerzustands (im Dialog-/Systemkontext: Impulsdichte, Präzision und Strukturierungsgrad von $U$ relativ zu $T$; im Sensorik-/Feld-Kontext: Signalstärke bzw. Kopplungsfaktor zwischen Quelle und Messkanal).
* **$\Psi$ (Phasen- und Kohärenzbezug):** Grad der zeitlichen bzw. strukturellen Abstimmung und Kohärenz zwischen Impuls, Rückkopplung und Trägerzustand (im Dialog-/Systemkontext: Anschlussfähigkeit über aufeinanderfolgende Zyklen hinweg; im Sensorik-/Feld-Kontext: relative Phasenlage oder Kohärenz zwischen Referenz- und Messsignal).

### Null-Experimente (Wann der Schwellensprung ausbleiben muss)

1. **Kein Kopplungsimpuls ($\rho \approx 0$):** Ohne gezielten Impuls bleibt $c$ flach im Grundrauschen; ein Sprung über $0.70$ gilt als Mess- oder Offsetartefakt.
2. **Inkohärenter oder phasenverschobener Reiz (ungünstiges $\Psi$):** Gleicher Impulsaufwand ohne tragende Phasenlage darf kein stabiles Hochkopplungs-Plateau ($c \ge 0.70$) erzeugen; sonst liegt ein reiner Amplituden- oder Energieeffekt statt einer Phasen-/Kopplungsschwelle vor.
3. **Entkoppelter / abgeschirmter Kanal:** Tritt derselbe Kurvenverlauf im getrennten oder abgeschirmten Kanal auf, liegt eine Stör- oder Kanal-Einkopplung vor.

---

## 3. Prüfprotokoll in vier Phasen

| Phase | Zeitfenster (Referenz) | Erwartetes Verhalten | Falsifikationskriterium (Wann gilt der Lauf als gescheitert?) |
| :--- | :--- | :--- | :--- |
| **I. Baseline / Anlauf** | $t = 0.0 \dots 2.0$ | Niedrige Grundkopplung ($c < 0.35$, Referenz $0.199 \dots 0.2396$), Abtasten ohne vorzeitige Sättigung | Sofortiger Vollausschlag ohne Impuls (Messartefakt / Offsetsättigung) |
| **II. Übergangs- & Kippfenster** | $t = 2.5 \dots 3.0$ | Nicht-linearer Sprung durch den Übergangsbereich auf $c \ge 0.70$ (Referenz $0.328 \rightarrow 0.718$) | Rein linearer Drift oder Verharren unter $c = 0.35$ |
| **III. Resonanz-Plateau** | $t = 3.0 \dots 5.5$ | Stabile Hochkopplung ($c \ge 0.70$, Referenz $0.718 \dots 0.8131$) mit kohärenter Rückkopplung | Unkontrolliertes Oszillieren oder sofortiger Zusammenbruch nach einem Takt |
| **IV. Relaxation** | $t = 6.0 \dots 7.5$ | Stetiges, gedämpftes Abklingen ($0.7512 \rightarrow 0.5834$) bei nachlassendem Antrieb | Einfrieren auf Maximalwert (Software-/Sensor-Hänger) |

---

## 4. Übertragung auf konkrete Testumgebungen & Abgrenzung

* **Ebene A – Informations- und Dialog-Kopplung (`KI-Symbiose`):** Messung der Kohärenz, Begriffsschärfung und Strukturverdichtung über mehrere Interaktionsrunden ($G, T, U \rightarrow S$).
* **Ebene B – Feld- und Hardware-Sensorik (`CPBasic-Limen-Emergenz`, `KT-EGS-EP-Saarland`):** Mehrkanalige Phasen- und Differenzmessung (z. B. differenzielle Sensorik gegen Gleichtaktstörungen), um echte Feld- und Phasenverschiebungen sauber von Netzbrummen, Temperaturdrift und Rauschen zu trennen.
* **Status-Abgrenzung:** Die bisher dokumentierten Läufe belegen die **interne Modell- und Simulationskonsistenz**. Ein externer physikalischer Beleg erfordert kalibrierte Messreihen nach dem obigen 4-Phasen-Protokoll.

---

## 5. Lizenz & Urheberschaft

* **Urheber:** `bouly2812`
* **Lizenz:** Creative Commons Namensnennung – Nicht kommerziell 4.0 International (**CC BY-NC 4.0**) – Details siehe [`../LICENSE.md`](../LICENSE.md).
