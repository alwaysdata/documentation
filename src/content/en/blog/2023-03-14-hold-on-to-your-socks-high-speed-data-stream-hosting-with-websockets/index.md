---
title: "Hold on to your socks: high-speed data stream hosting with WebSockets"
description: "Host a WebSocket server application"
date: 2023-03-14
authors: ["Matthias Dugué"]
---

Created by the [WHATWG](https://websockets.spec.whatwg.org) in 2011 and standardized by the
[IETF](https://datatracker.ietf.org/doc/html/rfc6455) the same year, the [WebSocket](https://en.wikipedia.org/wiki/WebSocket)
protocol has let web application developers break free from the traditional TCP client-server model for real-time data
transfer for more than 10 years.

In this original model, the client requests a resource from the server, the server returns it, and the communication
ends. In particular, the server can't easily "push" messages to the client, such as notifications.

WebSocket brings support for two-way communication (called *full-duplex*). The server can now spontaneously "push" data
to the client, and the client can subscribe to the messages that it's interested in, and then react to them. Application
interactivity, right in the browser!

In 2023, how do you host a WebSocket server application?

![](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExNHN0ZjVpaDl5dmpzajlrMHhtMjdmNjdsZmE1dDZkdDJjcGxsMmI0dCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3orifaveUBlsnIAdPO/giphy.gif)

## Back to basics

Let's go back to the fundamentals: WebSocket is a network protocol in the application layer (of the famous [OSI
model](https://en.wikipedia.org/wiki/OSI_model)). So you don't need to be a network expert to use it: everything happens
in the code. It uses a traditional TCP connection between the client and the server, and the HTTP architecture.

To keep it simple:

1. The client loads a first application resource (HTML + JS) from the server.
2. This resource opens a connection to the WebSocket server to receive its notifications.
3. The WebSocket server registers the client as a recipient, and pushes the relevant data to it when needed.
4. The client, which was waiting until then, receives the data streams from the server and can process this data.

Note that WebSocket contains *Web*: the architecture isn't different from traditional web applications. It still uses
HTTP/TCP, only with another application protocol. This means that you need dedicated libraries.

## A service that goes "pong"

Many libraries offer WebSocket support, in almost every available web language. For this demonstration[^1], we
implement a small WebSocket server in Node.js, and then in Python. You're free to write it in PHP, Ruby, Java, or Perl.

Our example is very simple: after it connects, the client can send the `ping` message to the server. One second later,
the server sends `pong` back to all of the connected clients. This simple example shows the interactivity between all of
the connected parts of the application (that is, *broadcasting*).

### In Node.js

Currently, the best-known library to build a WebSocket server application in Node.js is
[websockets/ws](https://github.com/websockets/ws). Add the `ws` package to your project with `npm`[^2], and create a
`wss.js` file for your WebSocket server:

```javascript
import WebSocket, { WebSocketServer } from 'ws';

const wss = new WebSocketServer({
  host: process.env.IP || '',
  port: process.env.PORT || 8080
});
```

For more flexibility, we bind the WebSocket server to the `IP` and `PORT` pair from the environment variables, with a
fallback to port `8080` to make development easier.

The server is ready. Now give it its features. First, it must accept connections from clients:

```javascript
wss.on('connection', (ws) => {
  // log as an error any exception
  ws.on('error', console.error);
});
```

Then, when a client sends the `ping` message, the server must send `pong` back to all of the active clients:

```javascript
wss.on('connection', (ws) => {
  /* ... */
  ws.on('message', (data) => {
    // only react to `ping` message
    if (data != 'ping') { return }
    wss.clients.forEach((client) => {
      // send to active clients only
      if (client.readyState != WebSocket.OPEN) { return }
      setTimeout(() => client.send('pong'), 1000);
    });
  });
});
```

That's all. To start the WebSocket server, run the `wss.js` file with Node.js:

```shell
node wss.js
```

### Or in Python!

For a change from the usual examples, let's build the same WebSocket server in Python, with *asyncio* and
[websockets](https://pypi.org/project/websockets/). First, install the `websockets` package with `pip` in your venv, and
then create a `wss.py` file.

```python
#!/usr/bin/env python

import os

import asyncio
import websockets


async def handler(websocket): pass


async def main():
    async with websockets.serve(
        handler,
        os.environ.get('IP', ''),
        os.environ.get('PORT', 8080)
    ):
        # Run forever
        await asyncio.Future()


if name == "__main__":
    asyncio.run(main())
```

Now define the features: client registration, and message broadcast on `ping`. Expand the `handler` method, which
contains the logic of the server:

```python
connected = set()


async def handler(websocket):
    if websocket not in connected:
        connected.add(websocket)
    async for message in websocket:
        if message == 'ping':
            await asyncio.sleep(1)
            websockets.broadcast(connected, 'pong')
```

### The web client

The client stays simple: a webpage that directly embeds the JavaScript code that connects to the WebSocket server and
sends a `ping` on connection. It also has a method to send a new `ping` manually.

Create an `index.html` file for your client:

```xhtml
<!DOCTYPE html>
<script>
    WS_SERVER = 'localhost:8080'
    dateFormatter = new Intl.DateTimeFormat('en-US', {
        hour: "numeric",
        minute: "numeric",
        second: "numeric"
    })

    const websocket = new WebSocket(`ws://${WS_SERVER}/`)

    const ping = (msg) => {
        msg = msg || 'ping'
        console.log("Send message", msg)
        websocket.send(msg)
    }

    websocket.addEventListener('message', ({data}) => {
        console.log("Recv message", data, dateFormatter.format(Date.now()))
    })

    websocket.addEventListener('open', () => ping())
</script>
<p>Open the developer console and run the <code>ping()</code> function</p>
```

Start your WebSocket server (Python or Node.js), and open this HTML page with the devtools open. The `ping` and `pong`
messages appear in the console. Try it: run the `ping()` function manually in the devtools.

Now open this HTML page a second time in another tab, with the devtools open. Run the `ping()` function in either tab.
Both tabs receive the `pong` from the server.

Congratulations, you have a first level of two-way, *full-duplex*, client-server broadcast communication with
WebSocket!

![](https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExa3pkcmJzbWh4NmdnZ2tmeWdvZmo2bTIxcGc4MndqYngxYm5zNDhqaSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/psv1zrhPZM6WI/giphy.gif)

## Noot noot: website or web service?

The last step is to deploy this WebSocket server and the client to a production environment.

At **alwaysdata**, we offer several solutions to deploy tools that run for a long time, that is, that a client can reach
later: *Sites* and *Services*.

*Sites* need no explanation: you deploy a web server (Apache, WSGI, Node, and more) that a client later requests to get
resources over HTTP. The traditional, historical web.

*Services* run long-running processes in the environment of your account. These processes can be reachable by other
means than HTTP. For example, a Git-over-SSH repository server with [soft-serve](https://github.com/charmbracelet/soft-serve),
or an email monitoring or filtering system.

So, for a WebSocket server: *Sites* or *Services*?

You might think that Services are the right place—*a long-running process that can be reachable from outside*—but I
repeat it here: WebSocket contains *Web*! The WebSocket protocol is a software protocol that uses HTTP/TCP, like any
*Site*.

### A flawless plan

Your application has two building blocks: a client, and a WebSocket server. The WebSocket server can't serve resources
like a traditional web server (that isn't its role), so you need two sites:

1. A *Static files* site that serves your `index.html` client.
2. A second site, which matches the language of your WebSocket server, to run this server.

For the WebSocket server, use an address such as `[my-account].alwaysdata.net/wss`. Your WebSocket client must connect
to this address. Because the server is behind a `pathUrl` (and not at the root), select the *Exclude the path* checkbox.
Also set the *Idle time* to `0`, so that the system never stops the server, and so that connections to clients stay
active, even during long periods without activity.

![WebSocket site (Python)](images/wss-server-site-1_en.png)
![WebSocket site, advanced settings: idle time set to 0, and Exclude the path selected](images/wss-server-site-2_en.png)

Then edit the `index.html` file to set the URL of the WebSocket server in the `WS_SERVER` variable. Then create a
*Static files* site with the `[my-account].alwaysdata.net` address to serve this file.

![Static client site](images/wss-static-site_en.png)

Now go to this address: your WebSocket communication works!

![](https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExdzc1a2ZhaXFhc202ejg0ZDZybWw5aDZ0N2hsbjd6dDR0ZGZyaTY1aCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3ohryvw2Kca5ggPAAg/giphy.gif)

This article is only an introduction to WebSocket concepts, but it highlights several fundamentals:

1. WebSocket allows simultaneous two-way communication with multiple clients.
2. A WebSocket server runs alongside the web server of the application. The web server delivers the application to the
   browser, which starts it, but the WebSocket server is responsible for carrying the business data streams.
3. Even though it seems to be a different protocol, WebSocket uses the fundamentals of the web, its underlying building
   blocks, and its robust protocols.

You don't need to be a network expert to develop with WebSocket. You use what you already know well about the *Web*,
with its event model.

Now you're free to find the right uses for your needs: add data processing, carry JSON or binary formats, support
authentication, and more. Everything that you already know how to do on the web applies.

Get typing, and happy coding!

[^1]: and to avoid always doing the same thing
[^2]: or `pnpm`, or `yarn`
