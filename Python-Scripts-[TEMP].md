#scv.py
```python
import udp
import tcp
import http.server
import socketserver
import json
import subprocess
import threading
from threading import Thread
from flask import Flask
app = Flask(__name__)

UDP_IP = '127.0.0.1'
UDP_PORT = 8888
TCP_IP = '127.0.0.1'
TCP_PORT = 5005
BUFFER_SIZE = 1024
# udp.startServer(UDP_IP, UDP_PORT, BUFFER_SIZE)

def udpstart():
    print("UDP")
    udp.startServer(UDP_IP, UDP_PORT, BUFFER_SIZE)

def tcpstart():
    print("TCP")
    tcp.startServer(TCP_IP, TCP_PORT, BUFFER_SIZE)

def udpstop():
    udp.stopServer()

def tcpstop():
    tcp.stopServer()

def closeAll():
    udp.stopServer()
    tcp.stopServer()
    print("Close");

Thread(target = tcpstart).start()
Thread(target = udpstart).start()
closeAll()

@app.route('/api/server/status')
def index():
    udpStatus = udp.getStatus()
    tcpStatus = tcp.getStatus()
    server_status = '{"udp":%s,"tcp":%s}' % (str(udpStatus).lower(), str(tcpStatus).lower())
    res = app.response_class(server_status)
    res.headers["Content-Type"] = "application/json"
    return res

@app.route('/api/server/udp/start')
def index():
    udpstart()
    udpStatus = udp.getStatus()
    server_status = '{"udp":%s}' % (str(udpStatus).lower())
    res = app.response_class(server_status)
    res.headers["Content-Type"] = "application/json"
    return res

@app.route('/api/server/tcp/start')
def index():
    tcpstart()
    tcpStatus = tcp.getStatus()
    server_status = '{"tcp":%s}' % (str(tcpStatus).lower())
    res = app.response_class(server_status)
    res.headers["Content-Type"] = "application/json"
    return res

@app.route('/api/server/udp/stop')
def index():
    udpstop()
    udpStatus = udp.getStatus()
    server_status = '{"udp":%s}' % (str(udpStatus).lower())
    res = app.response_class(server_status)
    res.headers["Content-Type"] = "application/json"
    return res

@app.route('/api/server/tcp/stop')
def index():
    tcpstop()
    tcpStatus = tcp.getStatus()
    server_status = '{"tcp":%s}' % (str(tcpStatus).lower())
    res = app.response_class(server_status)
    res.headers["Content-Type"] = "application/json"
    return res

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=1337)
    

```

#tcp
``` python
#!/usr/bin/python
import socket
import sys
import requests
import json

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
status = False
def getStatus():
    return status

def startServer(tcp_ip, tcp_port, buffer_size):
    s.bind((tcp_ip, tcp_port))
    s.listen(1)
    print('TCP started!')

    while 1:
            conn, addr = s.accept()
            print('Connection address:'+ addr)
            recvdata = conn.recv(buffer_size)
            if not recvdata:
                    print('Error')
                    conn.send("400")
    #               break
            else:
                    data = {'senderid':recvdata[:1]} #enter correct body
                    url = "http://localhost/api/cart" #enter correct URL!
                    headers = {'Content-type': 'application/json', 'Accept': 'text/plain'}
                    r = requests.post(url, data=json.dumps(data), headers=headers, timeout=10)
                    if r.status_code == 200:
                            conn.send("200")
                            print("Success")
                    else:
                            conn.send(str(r.status_code))
                            print("Error:"+ r.status_code)

def stopServer():
    status = False
    s.close()

```

#udp
```python
#!/usr/bin/python
import socket
import requests
import json

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
status = False
def getStatus():
    return status

def startServer(udp_ip, udp_port, buffer_size):
    sock.bind((udp_ip,udp_port))
    print("Socket open - waiting for packages")
    status = True
    #s.listen(0)
    #s.accept()
    while True:
            print("In while");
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