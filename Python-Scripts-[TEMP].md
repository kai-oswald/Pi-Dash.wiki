# srv.py
```python
import udp
# import tcp
import http.server
import socketserver
import json
from flask import Flask
app = Flask(__name__)

UDP_IP = '127.0.0.1'
UDP_PORT = 8888
BUFFER_SIZE = 1024
# udp.startServer(UDP_IP, UDP_PORT, BUFFER_SIZE)

@app.route('/')
def index():
    udp.startServer(UDP_IP, UDP_PORT, BUFFER_SIZE)
    udpStatus = udp.getStatus()
    tcpStatus = False
    server_status = '{"udp":%s,"tcp":%s}' % (str(udpStatus).lower(), str(tcpStatus).lower())
    res = app.response_class(server_status)
    res.headers["Content-Type"] = "application/json"
    return res

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=1337)
```
# udp.py
```python
#!/usr/bin/python
import socket
import requests
import json

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
status = False
def getStatus(udp_ip, udp_port):
    return status
        
def startServer(udp_ip, udp_port, buffer_size):
    sock.bind((udp_ip,udp_port))
    print("Socket open - waiting for packages")
    status = True
    #s.listen(0)
    #s.accept()
    while True:
            recvdata, addr = sock.recvfrom(buffer_size)
            print("received message:",recvdata)
            
            url = "http://localhost/api/cart"
            data = {'senderid': recvdata[:1]}
            headers = {'Content-type': 'application/json', 'Accept': 'text/plain'}
            r = requests.post(url, data=json.dumps(data), headers=headers)
            if r.status_code == 200:
                    print("Success")
            else:
                    print("Error")

def stopServer():
    status = False
    sock.close()
```
