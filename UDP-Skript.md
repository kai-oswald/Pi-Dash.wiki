UDP Skript für das öffnen des Sockets:
```python
#!/usr/bin/python
import socket
import requests
import json

UDP_IP = '192.168.1.1'
UDP_PORT = 8888
BUFFER_SIZE = 1024

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((UDP_IP,UDP_PORT))
print "Socket open - waiting for packages"
#s.listen(0)
#s.accept()
while True:
        recvdata, addr = sock.recvfrom(BUFFER_SIZE)
        print "received message:",recvdata

        url = "http://localhost/api/cart"
        data = {'senderid': recvdata[:1]}
        headers = {'Content-type': 'application/json', 'Accept': 'text/plain'}
        r = requests.post(url, data=json.dumps(data), headers=headers)
        if r.status_code == 200:
                print "Success"
        else:
                print "Error"
conn.close()


```