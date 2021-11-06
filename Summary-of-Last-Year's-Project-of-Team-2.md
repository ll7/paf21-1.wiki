# 

# Aufbau

Das Team 2 hat in Ihrer Struktur grundlegend in drei Kategorien aufgeteilt: 
1. Perception 
2. Planning
3. Acting

![](https://github.com/ll7/psaf2/blob/main/documentation/package_overview.svg)

## 1. Perception
Für die Wahrnehmung der Umgebung werden verschiedene Sensoren eingesetzt.
* RGB-Kamera (x=2.0, y=0.0, z=2.0)
* RGB-Kamera (x=-4.5, y=0.0, z=2.8)
* Lidar (x=0.0, y=0.0, z=0.5)
* Lidar (x=0.0, y=0.0, z=2.4)
* Radar (x=2.0, y=0.0, z=0.5)
* Kamera mit semantischer Segmentierung (x=2.0, y=0.0, z=2.0)
* Kamera mit semantischer Segmentierung (x=2.0, y=0.0, z=2.0) (andere Auflösung)
* Tiefenkamera (x=2.0, y=0.0, z=2.0)
* Direct Vision Standard (DVS) Kamera (x=2.0, y=0.0, z=2.0) 
* Global Navigation Satellite System (GNSS) (x=1.0, y=0.0, z=2.0)
* Inertial Measurement Unit (IMU) (x=2.0, y=0.0, z=2.0)
* Kollisionssensor (x=0.0, y=0.0, z=0.0)
* Lane Invasion Detector (x=0.0, y=0.0, z=0.0)

Die vollständige Sensorkonfiguration kann [hier](https://github.com/ll7/psaf2/blob/main/Acting/ego_vehicle/config/sensors.json) gefunden werden.

Weitere mögliche Sensoren können unter folgenden [Link](https://carla.readthedocs.io/en/latest/ref_sensors/) gefunden werden.


Für die Erkennung von Ampel und Straßenschildern wurde die Kamera mit der semantischen Segmentierung verwendet, um sich die Positionen mit den erkannten Objekten zu detektieren. Anschließend wurde diese Positionen verwendet, um sich das entsprechende Bild aus der RGB-Kamera auszuschneiden. Anhand der ausgeschnitten Bilder wurden die Objekte mittels OCR-Texterkennung erkannt. Die Ampeln wurden mithilfe der dominante Farbe erkannt. 


## 2. Planning 
Das Planning unterteilt sich in den lokalen Planer und den globalen Planer. Im globalen Planer werden die Karte in viele Straßenabschnitte (lanelets) unterteilt. Ein Straßenabschnitt besteht immer nur aus einer Spur. Mithilfe des Dijkstra -Algorithmus wird die Route im globalen Planer berechnet. Der lokale Planer berechnet die Route innerhalb eines Straßenabschnittes mit den aktuellen Sensorinformationen (z.B. Spurwechsel, Hindernis umfahren, Spur halten).

Zusätzlich enthält das Planning den Behavior Tree. Mit diesem ist es möglich zwischen den verschieden Aktionen anhand der aktuellen Situation zu entscheiden. Die Vorteile eines Behavior Trees ist der modulare Aufbau, der hierarchische Aufbau, die graphische Repräsentation, die Einfachheit und das explizite Handling von Sequenzen, Fallbacks, Interruptions. Der detaillierte Aufbau des Behavior Tree kann [hier](https://github.com/ll7/psaf2/tree/main/Planning/behavior_agent) gefunden werden. 


## 3. Acting
Der Aufbau für die Steuerung des Fahrzeuges wird im folgendem Bild dargestellt.
![](https://github.com/ll7/psaf2/blob/main/documentation/wiki/path-tracking/information-flow-pathtracking.svg)

Aus dem Aufbau ist zu erkennen, dass die Regelung für das Gaspedal und Bremspedal mithilfe eines PID-Regler umgesetzt wird. Der Lenkwinkel wird mit der [Stanley-Methode](https://github.com/ll7/psaf2/wiki/Path-Tracking-Algorithmen#stanley-methode) berechnet. In dieser Methode wird das Fahrzeug aus Vereinfachungsgründen auf die Dynamik eines Fahrrads beschränkt. In dieser Methode wird der Lenkwinkel umso größer, je weiter sich das Fahrzeug von der tatsächlichen Route befindet. Es wird in dieser Methode immer ein Punkt auf der Route vor dem Fahrzeug gewählt, der versucht wird anzufahren. Die Distanz des Punktes wird in Abhängigkeit der Geschwindigkeit gewählt.  

Als Literatur dient vor allem das Paper [Automatic Steering Methods for Autonomous Automobile Path Tracking](https://www.ri.cmu.edu/pub_files/2009/2/Automatic_Steering_Methods_for_Autonomous_Automobile_Path_Tracking.pdf).


# Conclusion
* Core Nodes (Planner, Radar, Vehicle Control) work well together. They are simple and very effective.
* Behavior Tree is a good choice as it helps debugging and understanding the system and gives structure.
* Line-Detection works okay, but horizontal lines appear very late on the semantic segmentation camera. That makes stopping at a line hard.

# Literatur
An weitere Literatur wird nichts angegeben.

# Unser Fazit
* Kein einheitliches Readme-/Wiki- Konzept.
* Schönere Aufbereitung der Ergebnisse.
* Getting started für ein System ohne vorherige Konfiguration (Schrittweise Erklärung) --> wissen nicht wie das Projekt richtig gestartet wird..
* Beispielkoordinaten angeben 
* Einfache Bilderkennung mit der Segmentierungskamera und der RGB-Kamera möglich

-> Dieses Projekt sollte nicht unbedingt weiterverfolgt werden.


