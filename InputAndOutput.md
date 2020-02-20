## Sockets

See [Sockets](Sockets).

## Ports

<tt>(import (foment base))</tt> to use these procedures.

procedure: <tt>(make-buffered-port _binary-port_)</tt>

Make a buffered binary port from <tt>_binary-port_</tt>; if <tt>_binary-port_</tt> is already
buffered, then it is returned. If the <tt>_binary-port_</tt> is an input port, then the new
buffered binary port will be an input port.  Likewise, if the <tt>_binary-port_</tt> is an
output port or an input and output port then the new textual port will be the same.

procedure: <tt>(make-ascii-port _binary-port_)</tt>

Make a textual port which reads and/or writes characters in the ASCII encoding to the
<tt>_binary-port_</tt>. If the <tt>_binary-port_</tt> is an input port, then the new textual
port will be an input port. Likewise, if the <tt>_binary-port_</tt> is an output port or an
input and output port then the new textual port will be the same.

procedure: <tt>(make-latin1-port _binary-port_)</tt>

Make a textual port which reads and/or writes characters in the Latin-1 encoding to the
<tt>_binary-port_</tt>. If the <tt>_binary-port_</tt> is an input port, then the new textual
port will be an input port. Likewise, if the <tt>_binary-port_</tt> is an output port or an
input and output port then the new textual port will be the same.

procedure: <tt>(make-utf8-port _binary-port_)</tt>

Make a textual port which reads and/or writes characters in the UTF-8 encoding to the
<tt>_binary-port_</tt>. If the <tt>_binary-port_</tt> is an input port, then the new textual
port will be an input port. Likewise, if the <tt>_binary-port_</tt> is an output port or an
input and output port then the new textual port will be the same.

procedure: <tt>(make-utf16-port _binary-port_)</tt>

Make a textual port which reads and/or writes characters in the UTF-16 encoding to the
<tt>_binary-port_</tt>. If the <tt>_binary-port_</tt> is an input port, then the new textual
port will be an input port. Likewise, if the <tt>_binary-port_</tt> is an output port or an
input and output port then the new textual port will be the same.

procedure: <tt>(make-encoded-port _binary_port_)</tt>

Automatically detect the encoding of <tt>_binary_port_</tt> and make a textual port which reads
and/or writes characters in the correct encoding to the <tt>_binary_port_</tt>.

The UTF-16 byte order mark is automatically detected. Otherwise, the string `coding:` is
searched for in the first 1024 bytes of the <tt>_binary_port_</tt>. Following `coding:` should
be the name of a character encoding. Currently, `ascii`, `utf-8`, `latin-1`, and `iso-8859-1`
are supported. If the encoding can not be automatically determined, `ascii` is used.

procedure: `(file-encoding)`<br>
procedure: <tt>(file-encoding _proc_)</tt><br>
procedure: <tt>(_proc_ _binary-port_)</tt>

`file-encoding` is a parameter. <tt>_proc_</tt> is called by `open-input-file` and
`open-output-file` to return a textual port appropriate for the encoding of a binary port.

The following example will open a file encoded using UTF-16.

    (parameterize ((file-encoding make-utf8-port))
        (open-input-file "textfile.utf8"))

procedure: <tt>(want-identifiers _port_ _flag_)</tt>

Textual input ports can read symbols or identifiers. Identifiers contain location information
which improve error messages and stack traces. If <tt>_flag_</tt> is `#f` then symbols will be
read from <tt>_port_</tt> by read. Otherwise, identifiers will be read.

procedure: <tt>(port-has-port-position? _port_)</tt>

Returns `#t` if <tt>_port_</tt> supports the `port-position` operation.

procedure: <tt>(port-position _port_)</tt>

Returns the position of the next read or write operation on <tt>_port_</tt> as a non-negative
exact integer.

procedure: <tt>(port-has-set-port-position!? _port_)</tt>

Returns `#t` if <tt>_port_</tt> supports the `set-port-position!` operation.

procedure: <tt>(set-port-position! _port_ _position_)</tt>
procedure: <tt>(set-port-position! _port_ _position_ _whence_)</tt>

Sets the position of the next read or write operation on <tt>_port_</tt>. The
<tt>_position_</tt> must be an exact integer taken as relative to <tt>_whence_</tt> which may
be `begin`, `current`, or `end`.  If <tt>_whence_</tt> is not specified, then `begin` is used.

## Console

`(import (foment base))` to use these procedures.

procedure: <tt>(console-port? _obj_)</tt>

Return `#t` is <tt>_obj_</tt> is a console port and `#f` otherwise.

procedure: <tt>(set-console-input-editline! _port_ _flag_)</tt>

<tt>_port_</tt> must be a console inport port. _flag_ must be `#t` or `#f`. Turn on or off
editline mode for <tt>_port_</tt>.

procedure: <tt>(set-console-input-echo! _port_ _flag_)</tt>

<tt>_port_</tt> must be a console inport port. <tt>_flag_</tt> must be `#t` or `#f`. Turn on or
off echo mode for <tt>_port_</tt>.
