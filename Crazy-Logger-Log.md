## Crazy Logger Log

Goal: Create a web based logger served from the RC to aid in debugging the position data.

TODO
 - Create Logger class
 - Create HTTP server
 - Create websocket server
 - Create JS API and write web page
 - Write some example modules 

### Investigate OBJ http and websocket server
 - Uses NanoHTTPD web server
```java
new NanoHTTPD(port) {
  public Response serve(IHTTPSession session) {
    // process request
  }
}
```


 - Websocket uses org.java_websocket.server.WebsocketServer
 - I could use that or make my own websocket server:
 - https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_a_WebSocket_server_in_Java
 - https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_servers

### Making my own websocket server
 - Oof...
 - First make http server using the java ServerSocket class...
 - Then use that to make websocket connections when a browser attempts to upgrade the connection
### Make http server with `SocketServer`
 - Make server with `new SocketServer(int port)`, but to accept connections, `server.accept()` must be run on a separate thread
   - `server.accept()` blocks until a new connection has been initiated...
```java
serverThread = new Thread() {
    @Override
    public void run() {
        try {
            ServerSocket serverSocket = new ServerSocket(8080);
            //noinspection InfiniteLoopStatement
            while (true) {
                new Connection(serverSocket.accept()); // accept the next socket connection and pass it to Connection class (to be defined soon) which does not block
            }
        } catch (IOException ignored) {}
    }
};
serverThread.start();
```
 - When a simple http requst comes in, I need to parse the headers and send back a simple http response.
   - To parse the headers, split by the colon (I'm hoping there's not more than one colon. This should be improved to meet the HTTP spec)
   - Use a BufferedReader to get each line. A Scanner did not seem to work because it does not return empty lines. The headers are ended by an empty line which indicates the end of the header section.
   - Store the headers in a Map for ease of access later (we'll need these for websockets later)
```java
private Map<String, String> readHeaders(InputStream input) throws IOException {
    BufferedReader in = new BufferedReader(new InputStreamReader(input));
    Map<String, String> headers = new HashMap<>();
    String statusLine = in.readLine();
    while (true) {
        String line = in.readLine();
        if (line.isEmpty())
            break;
        String[] parts = line.split(": ");
        headers.put(parts[0], parts[1]);
    }

    return headers;
}
```


   - An HTTP response does not *require* any headers, but I'll put a few that are good to have:
     - Content-Length, Content-Type, and Connection
   - Write these to the output stream of the socket using CRLF line endings (`\r\n`) instead of just `\n` (HTTP Spec)
```java
private void writeResponse(OutputStream stream, String body) throws IOException {
    String[] headers = {
            "HTTP/1.1 200 OK",
            "Connection: close",
            "Content-Type: text/html",
            "Content-Length: " + body.length()
    };
    StringBuilder response = new StringBuilder();
    for (String header : headers) {
        response.append(header);
        response.append("\r\n");
    }
    response.append("\r\n");
    response.append(body);

    stream.write(response.toString().getBytes());
}
```
*I wrote this to be expandable later with custom headers, that's why I used a stringbuilder and didn't just write the headers statically.*

### Try sending a simple piece of data!
```java
// in Connection class used earlier
Connection(Socket socket) throws IOException {

    System.out.println("Request recieved!");
    
    Map<String, String> headers = readHeaders(socket.getInputStream());
    
    writeResponse(socket.getOutputStream(), "<h1>Hello World!</h1>");
    
    socket.close();
}
```
Outputs `Hello World!` successfully!

### Now attempt to find websocket requests:
*Note: Tested using the console on an `about:blank` page in Safari.*
 - I need to know when the connection is an attempted websocket connection
   - MDN says it will have two headers: `Connection: Upgrade` and `Upgrade: websocket`. We can check for these headers in every request received to see if it's a websocket:
```java
// in Connection constructor
if (    headers.containsKey("Upgrade") &&
        "websocket".equals(headers.get("Upgrade")) &&

        headers.containsKey("Connection") &&
        "Upgrade".equals(headers.get("Connection"))
) {
    new WebSocket(socket, headers); // To be defined soon
    return;
}
```
 - Now that we have the socket connection, we need to complete the handshake as in the MDN documentation:
   - The handshake is a base64-encoded SHA-1 digest of the key in the `Sec-WebSocket-Key` header concatenated with the magic string ` 258EAFA5-E914-47DA-95CA-C5AB0DC85B11`.
   - This handshake must be sent back in a `101 Switching Protcols` response in the `Sec-WebSocket-Accept` header without closing the connection. This finishes opening the websocket for further communication.
```java
// in WebSocket class
WebSocket(Socket socket, Map<String, String> headers) {
    System.out.println("MAKING A WEBSOCKET");
    try {
        // These headers do not change, so I can hardcode them.
        byte[] response = ("HTTP/1.1 101 Switching Protocols\r\n"
                + "Connection: Upgrade\r\n"
                + "Upgrade: websocket\r\n"
                + "Sec-WebSocket-Accept: "
                + Base64.getEncoder().encodeToString(
                    MessageDigest.getInstance("SHA-1").digest(
                        (headers.get("Sec-WebSocket-Key") + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11").getBytes(StandardCharsets.UTF_8)
                    )
                )
                + "\r\n\r\n" // End of headers section
        ).getBytes(StandardCharsets.UTF_8);
        
        socket.getOutputStream().write(response);
        
        System.out.write(response);  // log the response to the console for debugging
        System.out.println("New Connection!");
    } catch (NoSuchAlgorithmException | IOException ignored) {}
}
```
 - Note, this socket needs to not be garbage collected, so make a static `Vector<WebSocket>` and store this WebSocket instance so the reference is not lost and we can find it in the future.

 - Now I have a valid, open websocket connection. Connect to it using Safari:
   - Go to `about:blank` (yes, it's a valid URL) and open the web console.
   - Connect to the websocket. Use the `ws://` protocol (one `s` indicates it's insecure (like `http://`), `wss://`is the secured `https://` equivalent
```js
var socket = new WebSocket("ws://localhost:8080"); // assuming it's running on port 8080
```
 - Now the network pane shows a websocket connection to localhost that's open and running.
 - We can send messages to our server with:
```js
socket.send("Message!");
```
 - Now to make the server parse that message.

### Parse WebSocket message from client
 - According to MDN, the websocket messages are XOR masked with four masking bits also sent in the message. See [here](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_a_WebSocket_server_in_Java) for more explanation on how this works. For now, until I have good reason to do otherwise, we'll assume all messages are 127 bytes or less since we're probably going to just be sending small update messages through the websocket.
 - First we need to read the message into a byte array for us to process:
```java
int nRead;
byte[] data = new byte[socket.getInputStream().available()];
nRead = socket.getInputStream().read(data, 0, data.length);
```
 - This contains `nRead`, the number of bytes actually read, and a byte array of the message data.
 - Since we're assuming the message is 127 bytes or less, if it's more we need to discard it and report an error. We've already read it all above, so we don't have to worry about clogging the buffer.
```java
if (nRead >= 128) {
    System.err.println("Socket message too long!");
    return;
}
```
 - Now that we have the byte array, let's decode it.
 - Java bytes are signed (-127 to 127), so to get a byte value from 0 to 255, use bitwise &: `byte & 0xFF`
 - We need to make sure it's a finished text message (`FIN 0x80 | Opcode 0x01`). We have no idea how to handle it if it's not. (Note: the close Opcode is 0x08 which we will eventually need to process correctly to close the socket).
```java
if ((data[0] & 0xFF) != 0x81) {
    System.err.println("Invalid byte in message to decode.");
    return ""; // just ignore the message since we don't understand it
}
```
 - The last seven bits of the second byte is the length under our assumption that the message is less than 128 bytes long:
```java
int size = data[1] & 0b01111111;
```
 - The next four bytes is the XOR masking key. Let's save that for later:
```java
byte[] key = Arrays.copyOfRange(data, 2, 6);
```
 - The last size bytes is the encoded data. We'll save it in a byte array to be decoded soon:
```java
byte[] decoded = Arrays.copyOfRange(data, 6, size + 6);
```
 - Now we can loop through the last of the bytes and mask them with the key to decode the message:
```java
for (int i = 0; i < size; i++) {
    decoded[i] ^= key[i & 0x3];
}
```
 - Now encapuslate this whole process in a nice method:
```java
private String decodeMessage(InputStream stream) throws IOException {
    int nRead;
    byte[] data = new byte[stream.available()];
    nRead = stream.read(data, 0, data.length);

    if (nRead >= 128) {
        System.err.println("Socket message too long!");
    }

    if ((data[0] & 0xFF) != 0x81) {
        System.err.println("Invalid byte in message to decode.");
        return "";
    }

    byte[] key = Arrays.copyOfRange(data, 2, 6); // get the 4 bytes of the key
    System.out.println(Arrays.toString(key));
    int size = data[1] & 0b01111111;
    byte[] decoded = Arrays.copyOfRange(data, 6, size + 6);

    for (int i = 0; i < size; i++) {
        decoded[i] ^= key[i & 0x3];
    }
    System.out.println(Arrays.toString(decoded));

    return new String(decoded);
}
```
 - Now add a method to poll for new messages:
```java
private void pollSocket() throws IOException {
    if (socket.getInputStream().available() > 0) {
        System.out.println("Recieved message from socket: " + decodeMessage(socket.getInputStream()));
    }
}
```
 - And one to poll all the websockets:
```java
static void pollSockets() {
    sockets.forEach(new Consumer<WebSocket>() {
        @Override
        public void accept(WebSocket webSocket) {
            try {
                webSocket.pollSocket();
            } catch (IOException ignored) {}
        }
    });
}
```
 - And make a new worker thread to poll all the websockets:
```java
// in Server class
workerThread = new Thread() {
    @Override
    public void run() {
        while (!Thread.currentThread().isInterrupted()) {
            WebSocket.pollSockets();
        }
    }
};

workerThread.start();
```
 - This way we can handle many different sockets at once and respond to all of them.
### Sending data through a websocket
 - The good news is we do not have to mask data we send. We just have to prefix it with 0x81 and the length (if the length is less than 128):
```java
private void socketSend(String data) {
    if (data.length() > 127) {
        System.err.println("Tried to send too much data!");
        return;
    }
    try {
        socket.getOutputStream().write(new byte[]{(byte) 0x81, (byte) data.length()});

        socket.getOutputStream().write(data.getBytes(StandardCharsets.UTF_8));
    } catch (IOException ignored) {}
}
```
 - To broadcast to all sockets, let's add a static method:
```java
public static void broadcast(String message) {
    sockets.forEach(new Consumer<WebSocket>() {
        @Override
        public void accept(WebSocket webSocket) {
            webSocket.socketSend(message);
        }
    });
}
```
### Now we can communicate with a websocket client and serve a simple http response!











