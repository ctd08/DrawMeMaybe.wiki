# Systemdiagramm (Input → Verarbeitung → KI → SVG → Roboter)

# Kommunikation zwischen Komponenten (z. B. Streamlit ↔ TCP-Server ↔ Roboter)
## Roboter
Der Roboter bekommt die Punkte über eine Datei im SVG-Format, die im Node " " ausgelesen wird. Dadurch kann über Movit2 oder die inverse Kinematik die Bahnplanung gemacht und gestartet werden.
### Vorrausetzungen
Es muss einmal Movit  
```sudo apt install ros-humble-moveit```  -> humble durch ros2 version ersetzen
die Bibliothek
Pythenpaket für die SVG-Pafade  
```pip install svgpathtools```
### Node schreiben
Das Node ist in Python geschrieben und befeindet sich in der Datei "draw_svg_lift_draw.py"  
Dabei ist der Scale anpassbar und 0.001 entspricht mm und die z-hight ist der Abstand zur Zeichenfläche.
### Paketstruktur
my_ur5e_svg/  
├── package.xml  
├── setup.py  
├── resource/  
├── my_ur5e_svg/  
│   ├── __init__.py  
│   ├── draw_svg_line.py  
│   └── line.svg  
### setup.py
Ist in der date setup.py zu finden

### Starten
#### Bauen
```colcon build --packages-select my_ur5e_svg ```
```source install/setup.bash ``` 
#### UR5e und Moveit starten
```ros2 launch ur_robot_driver ur5e_bringup.launch.py robot_ip:=192.168.56.101```  
```ros2 launch moveit2_tutorials demo.launch.py ``` 
#### Node starten
```ros2 run my_ur5e_svg draw_svg_line```


# Netzwerkaufbau (zwei Laptops, lokale Verbindung, etc.)
PC:
- Betriebssystem: Ubuntu 22.04.5LTS   
- Passwort:rosrunner  
- IP: 192.168.1.30  
- Python 3.12
- Streamlead
- Webserver
- 

Roboterarm  
- Version: UR5e  
- IP: 192.168.1.3  

Tablets:  
- IP: autamtische IP  
- Passwort:   

## Apache-Webserver Installaion
### 1. System aktualisieren
```sudo apt update```  
```sudo apt upgrade -y```  
### 2. Apache2 installieren
```sudo apt install apache2 -y```
### 3. Status prüfen  
```sudo systemctl status apache2```  
Es sollte soetwas wie:  
```active (running)```  
erscheinen
### 4. Testen
Um zu testen ob der auch etwas anzeigt, gibt man im Browser folgendes ein:  
```http://<deine-server-ip>```

### Firewall
```sudo ufw allow 'Apache Full'```  
```sudo ufw reload```  

Und mit folgendem Befehl kann die Einstellung der Firewall überprüft werden:  
```sudo ufw status```  

Die Webseiten (falls Nichts Anderes konfiguriert ist) liegen standardmäßig in:  
```/var/www/html```

### Restart des Webservers
Der ganze Webserver neu starten mit:  
```sudo systemctl restart apache2```  
und nur die Konfiguration neu einlesen mit:  
```sudo systemctl reload apache2```  

### Rechte für den Apache2-Dienst
Dazu sollte noch beachtet werden dass der Diest auch das Verzeichis auch lesen kann.
Name: www-data -> eigener Benutzer für den Dienst
Bei den Dateien sollte entweder
- der Eigentümer www-run der Dateien und der Ordner sein
oder
- der Gruppe www-run der Dateien und Ordner sein.
Der Benuther oder die Gruppe sollte mindestens lesend auf das Verzeichnis zugreifen können

Befehle zum Umänder der Rechte:  
- Eigentümer der Verzeichisse ändern:  
```sudo chown -R www-data:www-data /var/www/meineseite```  
- Gruppe der Verzeichnisse auf www-run ändern:  
```sudo chgrp -R www-data:www-data /var/www/meineseite```  
- Zugriffsrechte ändern (nur lesen):  
```sudo chmod -R 755 /var/www/meineseite```

## Mit dem Roboterarm verbinden
### Ethernetverbingung einrichten
- Roboter eine feste IP-Verbenb
- PC eine feste IP-Adresse vergeben -> Settings->Network->Wired->IPv4->Manuel
### Berbindung prüfen
Mit dem Ping-Befehl  
```ping <IP-Adresse>```
### Ros2
#### Ros2 installieren
``` sudo apt install ros-humble-desktop```  
Ros2 sourcen:  
```source /opt/ros/humble/setup.bash```   
#### Ros2-Workspace vorbereiten
```mkdir -p ~/ur_ws/src```  
```cd ~/ur_ws/src```  
```git clone -b humble https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver.git```  
```git clone -b humble https://github.com/UniversalRobots/Universal_Robots_Client_Library.git```  
```sudo apt install ros-humble-ros2-control ros-humble-ros2-controllers```  
```cd ~/ur_ws```  
```rosdep install --from-paths src --ignore-src -r -y```  
```colcon build```  
```source install/setup.bash```  
### Roboter konfigurieren
1. Menü->Installation->URCaps->External Control hinzufügen  
2. Im Inatallationstab:
 - External Control-Knoten in das Programm ziehen
 - P-Adresse deines PCs eintragen → z. B. 192.168.56.1
 - Speichere das Programm, z. B. external_control.urp
### Ros2-Treiber starten
```cd ~/ur_ws```  
```source install/setup.bash```  
```ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur5e robot_ip:=192.168.56.101```  
### Programm am Roboter starten
- Auf dem Pendant dein Programm mit External Control öffnen.  
- Play drücken → Der Roboter übergibt die Kontrolle an ROS 2.  
### Verbindung testen
ros2 topic list
Danach sollte so etwas kommen:
/joint_states  
/scaled_joint_trajectory_controller/follow_joint_trajectory   
/io_states  
Um den erfolgreichen Test abzuschließen kann noch die Testbewegung ausführen
ros2 run ur_robot_driver test_move
# Datenfluss (wo werden Dateien gespeichert, übertragen, gelöscht)

# Technologien (Streamlit, OpenAI API, TCP-Sockets, Python, Robot SDK)