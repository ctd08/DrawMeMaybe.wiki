# Systemdiagramm (Input → Verarbeitung → KI → SVG → Roboter)

# Kommunikation zwischen Komponenten (z. B. Streamlit ↔ TCP-Server ↔ Roboter)

# Netzwerkaufbau (zwei Laptops, lokale Verbindung, etc.)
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

# Datenfluss (wo werden Dateien gespeichert, übertragen, gelöscht)

# Technologien (Streamlit, OpenAI API, TCP-Sockets, Python, Robot SDK)