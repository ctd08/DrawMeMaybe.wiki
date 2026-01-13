# Inatallation  
Inatallation von dem apache2 dienst  
```sudo apt update```  
```sudo apt install apache2```  

Dienst beim Hochfahren starten  
```sudo systemctl enable apache2```  

Dienst starten  
```sudo systemctl start apache2```  

Ports in der Firewall für den Apache-Dienst öffenen  
```sudo ufw allow 'Apache Full'```  
```sudo ufw status```  

Standardmäßig ist das Root-Verzeichnis in "/var/www/html"  

# Erweiterung des Webswervers  
Um den Inhalt in dem Ordner ~/drawmemaybe/DrawMeMaybe/fronten anzeigen zu können muss eine Konfigdatei in dem Verzeichnis /etc/apache2/sites-available hinterlegt werden.
## Https
Um Https über den Apache2-Dienst auflösen zu können müssen folgende Schritte gemacht werden:
### Verzeichnis für das SSL-Zertifikat anlegen  
```sudo mkdir /etc/apache2/ssl```  
```cd /etc/apache2/ssl```  

### Zertifikat erstellen
```openssl req -new -x509 -keyout myserver.pem -out myserver.pem -days 365 -nodes```  

### SSL-Modul-Port von dem Apache2-Dienstat aktivieren  
Es muss der Port in der Datai /etc/apache2/ports.conf aktiviert werden.  
Muss so aussehen:  

```Listen 80```
```<IfModule ssl_module>```
        ```Listen 443```
```</IfModule>```

```<IfModule mod_gnutls.c>```
        ```Listen 443```
```</IfModule>```  

### SSL-modul aktivieren
```a2enmod ssl```  
```sudo systemctl restart apache2```  
### Konfig
Bis hier ist der Dienst in der Lage Https-Anfragen entgegen zu nehmen zu beantworten, aber nur für das Root-Verzeichnis.  
Jetzt muss noch das Root-Verzeichnis für das Frontend konfiguriert werden.  

Die Konfig "/etc/apache2/sites-availabe/drawmemaybe.conf"sollte so ausschauen:  

<VirtualHost *:443>
        # The ServerName directive sets the request scheme, hostname and port that
        # the server uses to identify itself. This is used when creating
        # redirection URLs. In the context of virtual hosts, the ServerName
        # specifies what hostname must appear in the request's Host: header to
        # match this virtual host. For the default virtual host (this file) this
        # value is not decisive as it is used as a last resort host regardless.
        # However, you must set it for any further virtual host explicitly.
        #ServerName www.example.com

        ServerAdmin stephan.reckziegel@tha.de
        DocumentRoot /home/drawmemaybe/drawmemaybe/DrawMeMaybe/frontend/dist/
        ServerName www.drawmemaybe.local

        SSLEngine On
        SSLCertificateFile /etc/apache2/ssl/myserver.pem
        SSLCertificateKeyFile /etc/apache2/ssl/myserver.pem

        <Directory /home/drawmemaybe/drawmemaybe/DrawMeMaybe/frontend/dist/>
                Options Indexes FollowSymLinks
                Require all granted
                AllowOverride All
        </Directory>

        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        # error, crit, alert, emerg.
        # It is also possible to configure the loglevel for particular
        # modules, e.g.
        #LogLevel info ssl:warn

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        # For most configuration files from conf-available/, which are
        # enabled or disabled at a global level, it is possible to
        # include a line for only one particular virtual host. For example the
        # following line enables the CGI configuration for this host only
        # after it has been globally disabled with "a2disconf".
        #Include conf-available/serve-cgi-bin.conf
</VirtualHost>```

sudo apache2ctl configtest
ls /etc/apache2/sites-enabled/

### Rechte ändern
Jetzt ist der Zugriff auf das Verzeichnis im Home-Verzeichnis von Ubuntu hergestellt, nur Ubutu erlaubt den Zugriff die Dateien nicht. 
Es wird daher die im Webbrowser z.B. "Zugriff verweigert" erscheinen. 
Folgende Befehle beheben dies:  

```sudo chmod o+x /home/drawmemaybe```  
```sudo chmod -R o+rx /home/drawmemaybe/drawmemaybe/DrawMeMaybe/frontend/dist```   

### SSL-Host aktivieren
```a2ensite example.com```  
```/etc/init.d/apache2 force-reload```  

# Mangement
Folgende Befehle für den Server:
Apache2 starten  
```sudo systemctl start apache2```  

Apache2 stoppen  
```sudo systemctl stop apache2```  

Apache2 neu starten  
```sudo systemctl restart apache2```  

Apache2 Konfig neu einlesen  
```sudo systemctl reload apache2```  

Apache2 status abfragen  
```sudo systemctl status apache2```  

Das Ganze Management ist auch in der server-start.sh erstellt.  
# Troubleshooting  
Pfad konnte nicht gefunden werden:  
-> den richtigen Pfad in /etc/apache2/sites-available/drawmemaybe.conf ändern.
Parameter:  
- ```DocumentRoot ...```  
- ```<Directory Verz ... >```   
ändern   

Zugriff-Probleme:  
-> Rechte ändern  
```sudo chmod o+x /home/drawmemaybe```  
```sudo chmod -R o+rx /home/drawmemaybe/drawmemaybe/DrawMeMaybe/frontend/dist```  
oder
-> Port 443 und Port 80 öffnen
Ist der Port offen?  
```sudo ss -tlnp | grep 443```  

Status der Firewall überprüfen  
```sudo ufw status```

Port 80 öffnen  
```sudo ufw allow 80/tcp```  

Konfiguration neu einlesen  
```sudo ufw reload```  

Firewall aktivieren  
```sudo ufw enable```  
