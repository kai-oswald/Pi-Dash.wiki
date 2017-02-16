Bisheriges TCP Server Skript

```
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
                data = {'name': 'test'} #enter correct body
                url = "http://localhost/api/cart/"+recvdata #enter correct URL!
                headers = {'Content-type': 'application/json', 'Accept': 'text/plain'}
                r = requests.post(url, data=json.dumps(data), headers=headers)
                print r.text
                print "received data", recvdata
                conn.send("Success!")
conn.close()
```
