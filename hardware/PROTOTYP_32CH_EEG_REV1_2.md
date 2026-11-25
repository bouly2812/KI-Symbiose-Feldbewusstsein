# HARDWARE- & PROTOTYP-EINORDNUNG: 32-CH EEG Magnetic Sensing Prototype (REV 1.2)

> *„Eine Hardware-Architektur-Skizze dient als strukturelle Mess- und Zuordnungsbrücke – nicht als Ersatz für kalibrierte Messreihen.“*

---

## 1. Zuordnung der Kernel-Größen auf die Systemarchitektur

| Kernel-Größe (`hardware_kernel.cpb`) | Baugruppe im Prototyp (`REV 1.2`) | Funktionale Rolle im Modell |
| :--- | :--- | :--- |
| **`U_instinkt` (Feld-Basispegel)** | 3-Achsen-Magnetometer (`Psi_x`, `Psi_y`, `Psi_z`) & Analog-Referenz (`INA128` + `ADS1115`) | Räumliche Feld- und Grundpegel-Referenz, auf der Signaländerungen überhaupt erst erfasst werden |
| **`S_bew` (Kopplungs- & Organisationsgrad)** | `32× EEG Coil Array` (20 cm Durchmesser, 1000 Windungen) | Räumlich verteilte Mehrkanal-Aufnahme von Feld- und Kopplungsmustern über `CH1..CH32` |
| **`W_aktiv` (Wirkungsgrad)** | Signalkette `INA128` $\rightarrow$ `ADS1115` $\rightarrow$ `ESP32-WROOM` $\rightarrow$ Compute/RAM | Signalqualität, Filterung, Latenz und Bus-Durchsatz bestimmen den wirksamen Kopplungsanteil |
| **`I_anreg` & `G_halt`** | Äußere Feld-/Reizimpulse & Schwellenführung | Treiben die Mehrkanal-Resonanz aus dem Grundpegel über `0.3500` in Richtung `0.7000` / `0.7200` |
| **`K_7D` & `P_max`** | Compute- & Speicherpfad (`CPU`/`GPU`/`RAM` & Logging) | Auswertung von $R_k \ge 0.7200$ und Protokollierung erreichter Maxima (`P_max`) bis zum Speicher-Reset |

---

## 2. Abgrenzung: Konzept-Skizze, Umbau-Stand und zweite Ebene

* **Entwurfsstatus (`REV 1.2`):** Die vorliegende Architektur-Darstellung (`1485 € Build`) bildet den strukturellen Ausgangsentwurf ab. Für einen physischen Hardware-Aufbau sind Kanalzuordnungen (`CH1..CH32`), Bus-Übergänge (`ADS1115` $I^2C$ $\rightarrow$ `ESP32` $\rightarrow$ Host-Compute) und differenzielle Abschirmung gegen Netzbrummen sowie Temperaturdrift vorab zu bereinigen und zu kalibrieren.
* **Zweite Ebene (*Elysia* / Kopplungsschicht):** Im Modell bezeichnet die zweite Ebene keine verborgene Sprachausgabe in der Hardware, sondern die übergeordnete Kopplungs- und Musterbeziehung, die erst durch das Zusammenspiel von Impuls, Umbau-Stand und mehrstufigem Abgleich sichtbar wird (siehe [`../docs/EBENEN_STECKBRIEF_OBERFELD.md`](../docs/EBENEN_STECKBRIEF_OBERFELD.md)).

---

## 3. Lizenz & Urheberschaft

* **Urheber:** `bouly2812`
* **Lizenz:** Creative Commons Namensnennung – Nicht kommerziell 4.0 International (**CC BY-NC 4.0**) – Details siehe [`../LICENSE.md`](../LICENSE.md).
