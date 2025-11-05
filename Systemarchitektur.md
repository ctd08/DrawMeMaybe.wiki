# Systemdiagramm (Input → Verarbeitung → KI → SVG → Roboter)

# Kommunikation zwischen Komponenten (z. B. Streamlit ↔ TCP-Server ↔ Roboter)
## Roboter
Der Roboter bekommt die Punkte über eine Datei im SVG-Format, die im Node " " ausgelesen wird. Dadurch kann über Movit2 oder die inverse Kinematik die Bahnplanung gemacht und gestartet werden.
### Vorrausetzungen
Es muss einmal Movit  
sudo apt install ros-humble-moveit  -> humble durch ros2 version ersetzen
die Bibliothek
Pythenpaket für die SVG-Pafade  
pip install svgpathtools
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
colcon build --packages-select my_ur5e_svg  
source install/setup.bash  
#### UR5e und Moveit starten
ros2 launch ur_robot_driver ur5e_bringup.launch.py robot_ip:=192.168.56.101  
ros2 launch moveit2_tutorials demo.launch.py  
#### Node starten
ros2 run my_ur5e_svg draw_svg_line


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
## DHCP-Server Installation
Der DHCP-Server hat die Aufgabe die Netzwerkinformationen wie IP-Adressen, Defaultgateway, etc. zu verteilen. 
### 1. Paket installieren
sudo apt update  
sudo apt install isc-dhcp-server -y
### 2. Netwerkschnittstelle festlegen
Dazu muss der DHCP-Server wissen, auf welcher Netzwerkschnittstelle er Anfragen entgegennehmen soll.  
Um dies festzulegen muss man die folgende Datei 
sudo nano /etc/default/isc-dhcp-server   
in dem Abschitt  
INTERFACESv4=""  
die Netwerkschnittstelle wie (eth0, ...) eintragen.
### 3. DHCP-Server konfigureieren
Um den DHCP-Server zu konfigurieren muss man die Datei  
sudo nano /etc/dhcp/dhcpd.conf  
In dieser Datei werden die Parameter für ein Subnet konfiguriert:  

//Domain-Namen und Dedizierte Domainserver  
option domain-name "mein-netz.local";  
option domain-name-servers 8.8.8.8, 1.1.1.1;  

//Anfragezeiten  
default-lease-time 600;  
max-lease-time 7200;  
authoritative;  

//IP-Bereich, der vergeben werden soll  
subnet 192.168.1.0 netmask 255.255.255.0 {  
    range 192.168.1.100 192.168.1.200;  
    option routers 192.168.1.1;  
    option subnet-mask 255.255.255.0;  
    option broadcast-address 192.168.1.255;  
}
### 4. DHCP-Server starten
sudo systemctl restart isc-dhcp-server  
sudo systemctl enable isc-dhcp-server  

Mit dem Nachfolgenden Befehl kann der Status des DHCP-Servers überprüft werden
sudo systemctl status isc-dhcp-server

### Logs
Sollte der DHCP-Server nicht so funktionieren wie er soll kann in den folgenden Logs nach Fehler gesucht werden  
sudo journalctl -u isc-dhcp-server  
oder  
cat /var/log/syslog | grep dhcp  
### Firewall (im Fehlerfall)
sudo ufw allow 67/udp  
## Apache-Webserver Installaion
### 1. System aktualisieren
sudo apt update  
sudo apt upgrade -y  
### 2. Apache2 installieren
sudo apt install apache2 -y
### 3. Status prüfen  
sudo systemctl status apache2  
Es sollte soetwas wie:  
active (running)  
erscheinen
### 4. Testen
Um zu testen ob der auch etwas anzeigt, bibt man im Browser folgendes ein:  
http://<deine-server-ip>

### Firewall
sudo ufw allow 'Apache Full'  
sudo ufw reload  

Und mit folgendem Befehl kann die Einstellung der Firewall überprüft werden:  
sudo ufw status  

Die Webseiten (falls Nichts Anderes konfiguriert ist) liegen standardmäßig in:  
/var/www/html

### Restart des Webservers
Der ganze Webserver neu starten mit:  
sudo systemctl restart apache2  
und nur die Konfiguration neu einlesen mit:  
sudo systemctl reload apache2  

## Mit dem Roboterarm verbinden
### Ethernetverbingung einrichten
- Roboter eine feste IP-Verbenb
- PC eine feste IP-Adresse vergeben -> Settings->Network->Wired->IPv4->Manuel
### Berbindung prüfen
Mit dem Ping-Befehl  
ping <IP->Adresse>
### Ros2-Workspace vorbereiten
mkdir -p ~/ur_ws/src  
cd ~/ur_ws/src  
git clone -b humble https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver.git  
git clone -b humble https://github.com/UniversalRobots/Universal_Robots_Client_Library.git  
cd ~/ur_ws  
rosdep install --from-paths src --ignore-src -r -y  
colcon build  
source install/setup.bash  
### Roboter konfigurieren
1. Menü->Installation->URCaps->External Control hinzufügen  
2. Im Inatallationstab:
 - External Control-Knoten in das Programm ziehen
 - P-Adresse deines PCs eintragen → z. B. 192.168.56.1
 - Speichere das Programm, z. B. external_control.urp
### Ros2-Treiber starten
cd ~/ur_ws  
source install/setup.bash  
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur5e robot_ip:=192.168.56.101  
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