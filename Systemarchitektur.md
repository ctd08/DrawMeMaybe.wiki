# Systemdiagramm (Input → Verarbeitung → KI → SVG → Roboter)

# Kommunikation zwischen Komponenten (z. B. Streamlit ↔ TCP-Server ↔ Roboter)

# Netzwerkaufbau (zwei Laptops, lokale Verbindung, etc.)
## DHCP-Server Installation
Der DHCP-Server hat die Aufgabe die Netzwerkinformationen wie IP-Adressen, Defaultgateway, etc. zu verteilen. 
### 1. Paket installieren
sudo apt update
sudo apt install isc-dhcp-server -y
### 2.Netwerkschnittstelle festlegen
Dazu muss der DHCP-Server wissen, auf welcher Netzwerkschnittstelle er Anfragen entgegennehmen soll.
Um dies festzulegen muss man die folgende Datei 
sudo nano /etc/default/isc-dhcp-server
in dem Abschitt
INTERFACESv4=""
die Netwerkschnittstelle wie (eth0, ...) eintragen.

## Apache-Webserver Installaion
## Mit dem Roboterarm verbinden

# Datenfluss (wo werden Dateien gespeichert, übertragen, gelöscht)

# Technologien (Streamlit, OpenAI API, TCP-Sockets, Python, Robot SDK)