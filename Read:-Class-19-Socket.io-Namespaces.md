# Namespaces 
- Socket.IO allows you to "namespace" your sockets, which essentially means assigning different endpoints or paths. 
- This is a useful feature to minimize the number of resources (TCP connections) and at the same time separate concerns within your application by introducing separation between communication channels. 
## Default namespace
- We call the default namespace `/` and it's the one Socket.Io clients connect to by default, and the one the server listens to by default. 
- The namespace is identified by `io.sockets` or `io`.

Example: the following two will emit to all the sockets connected to `/`.
```
io.sockets.emit('hi','everyone');
io.emit('hi','everyone'); //short form
```
## Custom namespaces 
To set up a custom namespace, you can call the `of` function on the server side.
```
const nsp = io.of('/my-namespace');
nsp.on('connection', function(socket) {
  console.log('someone connected');
});
nsp.emit('hi', 'everyone!');
```
On the client side, you tell Socket.IO client to connect to that namespace:
`const socket = io('/my-namespace');`

## Sending messages from the outside-world
In some cases, you might want to emit events to sockets in Socket.Io namespaces/rooms from outside the context of your Socket.IO processes. To do that, you need your own channel and acquire additional modules. 
