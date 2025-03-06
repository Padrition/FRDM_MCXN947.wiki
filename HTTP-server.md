### Section index
* [HTTP server](https://github.com/Padrition/FRDM_MCXN947/wiki/HTTP-server)
  - [Introduction](https://github.com/Padrition/FRDM_MCXN947/wiki/HTTP-server/#introduction)
  - [Web server](https://github.com/Padrition/FRDM_MCXN947/wiki/HTTP-server/#web-server)
# Introduction
As part of my Bachelor thesis I needed to put to test the knowledge and experience I would gain through the journey of working with FRDM-MCXN947, Zephyr and MicroPython. I was given a choice to either pickup and continue development of UI library, try to integrate some AI model with the board using MicroPython Zephyr port, or build a web server from where it will be possible to control the board. I chose the latter and in this article I will walk you through how I did so.

# Web server
The product of this section is an http server that serves simple `HTML` content with some `JS` from where you could send a request back to the server. 

To work with networking it's needed to set everything up using a configuration file:
```
CONFIG_NETWORKING=y # Enables networking
CONFIG_NET_SOCKETS=y # Errors on build if disable
CONFIG_NET_SOCKETS_POLL_MAX=4
CONFIG_NET_IPV4=y # Enable IPv4 support. If this is enabled then the device is able to send and receive IPv4 network packets.
CONFIG_NET_TCP=y # Enable TCP 
CONFIG_NET_L2_ETHERNET=y # Add support for Ethernet, enabling selecting relevant hardware drivers.

CONFIG_NET_BUF_FIXED_DATA_SIZE=y # This two flags increase the buffer size 
CONFIG_NET_BUF_DATA_SIZE=2048 # so it's possible to send larger data like html
```

This config placed in `frdm_mcxn947_mcxn947_cpu0.conf` file will enable all that is need to send and receive `HTML` content.
Of all `CONFIG_NET_BUF_FIXED_DATA_SIZE` and `CONFIG_NET_BUF_DATA_SIZE` could be omitted, and it's still be possible to serve content from the server, but the amount of data that's possible to send will be around 300 bytes. This default tiny amount of data was problematic for me to server an `HTML` content, hence I've increased it.


The server code is an updated example code from `MicroPython` examples and looks something like this:
```python
import socket
import errno
from machine import Pin

red = Pin(("gpio0", 10), Pin.OUT)

CONTENT = b"""\
HTTP/1.0 200 OK
Connection: close
Content-Type: text/html

<html>
<head>
    <title>FRDM-MCXN947</title>
    <script>
        function turnOnRed() {
            fetch("/red_on").then(response => console.log("Red LED ON"));
        }
    </script>
</head>
<body style="background-color: #333;color: #ffffff">
    <h1>FRDM-MCXN947</h1>
    <button onclick="turnOnRed()">Turn Red LED %s</button>
</body>
</html>
"""

def main(micropython_optimize=False):
    print("starting")
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    
    addr = ("0.0.0.0", 8080)

    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    try:
        s.bind(addr)
    except OSError as e:
        print("Error:", e.errno, errno.errorcode.get(e.errno, "Unknown Error"))
        return
    s.listen(5)
    print("Listening, connect your browser to http://<this_host>:8080/")

    while True:
        res = s.accept()
        client_sock = res[0]
        client_addr = res[1]
        print("Client address:", client_addr)
        print("Client socket:", client_sock)

        if not micropython_optimize:
            client_stream = client_sock.makefile("rwb")
        else:
            client_stream = client_sock

        print("Request:")
        req = client_stream.readline()
        print(req)

        request_line = req.decode().split()
        if len(request_line) > 1:
            path = request_line[1]
        else:
            path = "/"

        while True:
            h = client_stream.readline()
            if h == b"" or h == b"\r\n":
                break
            print(h)
        
        if path == "/red_on":
            red.value(red.value() ^ 1)

            new_value = "ON" if red.value() > 0 else "OFF"
            client_stream.write(CONTENT % new_value)
        else:
            value = "ON" if red.value() > 0 else "OFF"
            client_stream.write(CONTENT % (value))

        client_stream.close()
        if not micropython_optimize:
            client_sock.close()
        print()

main()
```

In [the MicroPython example](https://github.com/micropython/micropython/blob/master/examples/network/http_server.py) `getaddrinfo` is used to retrive an address of a `localhost`, but it fails in this port, hence the code above directly binds `localhost:8080` to the network socket `s`. Then the code enters a loop and the socket awaits an incoming request to server it. Upon request client and request details are printed. Then follows a logic that examines the request and if it was for root of the address it returns the `CONTENT` with the current state of a LED, if the request for  `/red_on` it toggles LED value and returns the `CONTENT` with a new state of the LED, then the stream is closed.