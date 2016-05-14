The socket support in Foment is based on [SRFI 106: Basic socket
interface](http://srfi.schemers.org/srfi-106/srfi-106.html) with one important difference:
sockets are ports.

## Procedures

`(import (foment base))` to use these procedures.

procedure: <tt>(socket? _obj_)</tt>

Return `#t` if <tt>_obj_</tt> is a socket and `#f` otherwise.

procedure: <tt>(make-socket _address-family_ _socket-domain_ _ip-protocol_)</tt>

Return a new socket. To use this socket to listen for incoming connection requests,
`bind-socket`, `listen-socket`, and `accept-socket` must be used. To connect this socket with a
server, `connect-socket` must be used.  <tt>_address-family_</tt>, <tt>_socket-domain_</tt>,
and <tt>_ip-protocol_</tt> are specified below.

procedure: <tt>(bind-socket _socket_ _node_ _service_ _address-family_ _socket-domain_
_ip-protocol_)</tt>

Bind <tt>_socket_</tt> to <tt>_node_</tt> and <tt>_service_</tt>. <tt>_node_</tt> must be a
string. If <tt>_node_</tt> is the empty string, then the <tt>_socket_</tt> will be bound to all
available IP addresses. If <tt>_node_</tt> is `"localhost"`, then the <tt>_socket_</tt> will be
bound to all available loopback addresses. <tt>_service_</tt> must be a string. It may be a
numeric port number, for example, `"80"`. Or it may be the name of a service, for example,
`"http"`.  <tt>_address-family_</tt>, <tt>_socket-domain_</tt>, and <tt>_ip-protocol_</tt> are
specified below.

procedure: <tt>(listen-socket _socket_)</tt><br>
procedure: <tt>(listen-socket _socket_ _backlog_)</tt>

Start <tt>_socket_</tt> listening for incoming connections. <tt>_socket_</tt> must be bound
using `bind-socket` before calling `listen-socket`.

procedure: <tt>(accept-socket _socket_)</tt>

Wait for a client to connect to the <tt>_socket_</tt>. A new socket will be returned which can
be used to communicate with the connected client socket. <tt>_socket_</tt> may continue to be
used with `accept-socket` to wait for more clients to connect. <tt>_socket_</tt> must be put
into a listening state using `listen-socket` before calling `accept-socket`.

procedure: <tt>(connect-socket _socket_ _node_ _service_ _address-family_ _socket-domain_
_address-info_ _ip-protocol_)</tt>

Connect <tt>_socket_</tt> to a server. <tt>_node_</tt> and <tt>_service_</tt> must be strings.
<tt>_address-family_</tt>, <tt>_socket-domain_</tt>, <tt>_address-info_</tt>, and
<tt>_ip-protocol_</tt> are specified below.

procedure: <tt>(shutdown-socket _socket_ _how_)</tt>

Shutdown the <tt>_socket_</tt>. _how_ must be one of `*shut-rd*`, `*shut-wr*`, or `*shut-rdwr*`.

procedure: <tt>(send-socket _socket_ _bytevector_ _flags_)</tt>

Send the contents of <tt>_bytevector_</tt> on <tt>_socket_</tt>. <tt>_flags_</tt> must be `0`
or `*msg-oob*`.

procedure: <tt>(recv-socket _socket_ _size_ _flags_)</tt>

Wait for and receive a block of data of <tt>_size_</tt> bytes from <tt>_socket_</tt>. The data
will be returned as a bytevector. A zero length bytevector indicates that the peer connection
is closed.  <tt>_flags_</tt> must be `0`, `*msg-peek*`, `*msg-oob*`, or `*msg-waitall*`.

procedure: <tt>(get-ip-addresses _address-family_)</tt>

Return a list of the local IP addresses in the specified <tt>_address-family_</tt>.

## Flag Operations and Constants

These are the same as
[SRFI 106: Basic socket interface](http://srfi.schemers.org/srfi-106/srfi-106.html).

## Example

This is a simple example of using sockets. The client reads a line of text, converts it
to UTF-8, and sends it to the server. The server receives UTF-8, converts it to a string, and
writes it.

    (import (foment base))

    (define (server)
        (define (loop s)
    ;;        (let ((bv (recv-socket s 128 0)))
    ;;            (if (> (bytevector-length bv) 0)
            (let ((bv (read-bytevector 128 s)))
                (if (not (eof-object? bv))
                    (begin
                        (display (utf8->string bv))
                        (newline)
                        (loop s)))))
        (let ((s (make-socket (address-family inet) (socket-domain stream) (ip-protocol tcp))))
            (bind-socket s "localhost" "12345" (address-family inet) (socket-domain stream)
                    (ip-protocol tcp))
            (listen-socket s)
            (loop (accept-socket s))))

    (define (client)
        (define (loop s)
    ;;        (socket-send s (string->utf8 (read-line)) 0)
            (write-bytevector (string->utf8 (read-line)) s)
            (loop s))
        (let ((s (make-socket (address-family inet) (socket-domain stream) (ip-protocol tcp))))
            (connect-socket s "localhost" "12345" (address-family inet) (socket-domain stream)
                    0 (ip-protocol tcp))
            (loop s)))

    (cond
        ((member "client" (command-line)) (client))
        ((member "server" (command-line)) (server))
        (else (display "error: expected client or server on the command line") (newline)))


