Wie du jederzeit zurückgehst (wichtig!)

Falls irgendwas schiefgeht:

sudo cp drawmemaybe.conf.bak drawmemaybe.conf
sudo systemctl reload apache2


➡️ Apache ist sofort wieder im alten Zustand.


Backend: FastAPI, läuft lokal auf 127.0.0.1:8000

Frontend: über Apache serviert

Reverse Proxy: leitet HTTPS Requests an FastAPI weiter

1. Backend starten

Das Backend wird lokal über das einfache Script gestartet:

Script: start_backend.sh
#!/bin/bash
export PYTHONPATH="${PWD}"
echo "PYTHONPATH: $PYTHONPATH"

python3 -m uvicorn backend.main:app --host 127.0.0.1 --port 8000


Wichtige Hinweise:

Läuft auf 127.0.0.1:8000

Logs erscheinen im Terminal

Script blockiert das Terminal, bis es beendet wird (Ctrl+C)

2. Apache2 Reverse Proxy einrichten

Damit das Backend über HTTPS erreichbar ist, wird Apache als Reverse Proxy konfiguriert.

2.1 Module aktivieren
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod ssl
sudo systemctl restart apache2

2.2 VirtualHost für HTTPS

Datei erstellen: /etc/apache2/sites-available/drawmemaybe.conf

<VirtualHost *:443>
    ServerName www.drawmemaybe.local
    ServerAdmin stephan.reckziegel@tha.de

    # Frontend
    DocumentRoot /home/drawmemaybe/drawmemaybe/DrawMeMaybe/frontend/dist/

    SSLEngine On
    SSLCertificateFile /etc/apache2/ssl/myserver.pem
    SSLCertificateKeyFile /etc/apache2/ssl/myserver.pem

    <Directory /home/drawmemaybe/drawmemaybe/DrawMeMaybe/frontend/dist/>
        Options Indexes FollowSymLinks
        Require all granted
        AllowOverride All
    </Directory>

    # Reverse Proxy für FastAPI
    ProxyPass /api http://127.0.0.1:8000
    ProxyPassReverse /api http://127.0.0.1:8000

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>


Hinweis:

Alle Requests an /api werden automatisch an FastAPI weitergeleitet

Das Frontend bleibt über / erreichbar

2.3 Apache aktivieren
sudo a2ensite drawmemaybe.conf
sudo systemctl reload apache2


Prüfen, ob Apache läuft:

sudo systemctl status apache2


Firewall: Port 443 offen?

sudo ufw allow 443/tcp
sudo ufw reload

3. Frontend konfigurieren

Im Frontend muss die API-Base URL auf den Proxy zeigen:

const API_BASE = import.meta.env.PROD
  ? "https://www.drawmemaybe.local/api"
  : "http://localhost:8000";


Im Produktionsmodus (PROD) → /api über HTTPS

Lokal (localhost) → direkte Verbindung zu FastAPI

4. Testen

Backend starten:

./start_backend.sh


Apache Proxy testen:

curl https://www.drawmemaybe.local/api/health


Erwartet: {"status": "ok"}

Frontend im Browser öffnen:

https://www.drawmemaybe.local


Backend Requests gehen automatisch über den Proxy