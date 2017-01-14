UDP Skript:

> `#!/usr/bin/python`

> `import subprocess`

> `import socket`

> `import MySQLdb`

> `import requests`

> `import json`

> `db = MySQLdb.connect("localhost", "tobias", "tobias", "temps")`

> `curs = db.cursor()`

> `subprocess.call(["echo", "DB connected"]);`

> `sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)`

> `sock.bind(('192.168.1.1',8888))`

> `#s.listen(0)`

> `#s.accept()`

> `while True:`

>         `data, addr = sock.recvfrom(1024)`

>         `print "received message:", data`

>         `sql = "INSERT INTO test(ID, MESSAGE) VALUES ('1','%s')" % \`

>                 `(data)`

>         `url = "http://localhost/api/products"`

>         `data = {'name': 'Test', 'price': 0.1}`

>         `headers = {'Content-type': 'application/json', 'Accept': 'text/plain'}`

>         `r = requests.post(url, data=json.dumps(data), headers=headers)`

>         `print r.text`

>         `try:`

>                 `curs.execute(sql)`

>                 `db.commit()`

>         `except:`

>                 `print 'Fehler'`



WLAN Skript Treiber: https://gist.github.com/kmonsoor/59c47d05d8c6cb397c15cd5eba7909e8

Hostapd:

> ``interface=wlan0``

> ``#driver=rtl8192cu``

> ``ssid=wlantest``

> ``hw_mode=g``

> ``channel=1``

> ``wmm_enabled=1``

> ``country_code=DE``

> ``ieee80211d=1``

> ``auth_algs=1``

> ``wpa=222``

> ``wpa_key_mgmt=WPA-PSK``

> ``rsn_pairwise=CCMP``

> ``wpa_passphrase=testwlan``

Interfaces: 
/etc/network/interfaces

> `# Localhost`

> `auto lo`

> `iface lo inet loopback`

> `# Ethernet`

> `auto eth0`

> `allow-hotplug eth0`

> `iface eth0 inet manual`

> `# WLAN-Interface`

> `auto wlan0`

> `allow-hotplug wlan0`

> `iface wlan0 inet static`

> `address 192.168.1.1`

> `netmask 255.255.255.0`

> `# NAT und Masquerading aktivieren`

> `up /sbin/iptables -A FORWARD -o eth0 -i wlan0 -m conntrack --ctstate NEW -j ACCEPT`

> `up /sbin/iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT`

> `up /sbin/iptables -t nat -F POSTROUTING`

> `up /sbin/iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE`

> `# IP-Forwarding aktivieren`

> `up sysctl -w net.ipv4.ip_forward=1`

> `up sysctl -w net.ipv6.conf.all.forwarding=1`

> `# hostapd und dnsmasq neu starten`

> `up service hostapd restart`

> `up service dnsmasq restart`


Nginx Config (etc/nginx/sites-available/default)

> `server {`
>     `listen 80;`
>     `server_name 127.0.0.1;`
>     `index index.php;`
>     `error_log /var/log/nginx/error;`
>     `access_log /var/log/nginx/access;`
>     `root /var/www/html/Pi-Dash/dashpi/public;`

>     `location / {`
>         `try_files $uri $uri/ /index.php$query_string;`
> `#/index.php$is_args$args /index.php?$query_string;`
>     `}`

>     `location ~ ^(.+\.php)(.*)$ {`
>        `#        try_files $uri =404;`
>         `fastcgi_split_path_info ^(.+\.php)(/.+)$;`
>         `include fastcgi_params;`
>         `fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;`
> `#               fastcgi_param SCRIPT_NAME $fastcgi_script_name;`
>         `fastcgi_index index.php;`
>         `fastcgi_pass 127.0.0.1:9000;`
>     `}`
> `}`




`