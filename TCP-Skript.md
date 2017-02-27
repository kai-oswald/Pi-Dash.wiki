Bisheriges TCP Server Skript

```python
#!/usr/bin/python

import socket
import sys
import requests
import json

TCP_IP = '192.168.1.1'
TCP_PORT = 5005
BUFFER_SIZE = 1024

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.bind((TCP_IP, TCP_PORT))
s.listen(1)
print 'Server started at: ', TCP_IP,":", TCP_PORT

while 1:
        conn, addr = s.accept()
        print 'Connection address:', addr
        recvdata = conn.recv(BUFFER_SIZE)
        if not recvdata:
                print 'Error'
                conn.send("Error!")
#               break
        else:
                data = {'senderid':recvdata[:1]} #enter correct body
                url = "http://localhost/api/cart" #enter correct URL!
                headers = {'Content-type': 'application/json', 'Accept': 'text/plain'}
                r = requests.post(url, data=json.dumps(data), headers=headers, timeout=10)
                if r.status_code == 200:
                        conn.send("200")
                        print "Success"
                else:
                        conn.send(str(r.status_code))
                        print "Error:", r.status_code
conn.close()


```
