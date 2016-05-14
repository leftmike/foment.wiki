## Continuation Marks

The implementation of continuation marks is based on John Clements' dissertation: _Portable and
high-level access to the stack with Continuation Marks_.

The syntax `with-continuation-mark` expands directly into a call to the procedure
`%mark-continuation`.

    (define-syntax with-continuation-mark
        (syntax-rules ()
            ((_ key val expr) (%mark-continuation key val (lambda () expr)))))

procedure: <tt>(%mark-continuation _who_ _key_ _val_ _thunk_)</tt>

`%mark-continuation` looks at the front of the continuation to see what procedure it would
return to, if it were to return. If that procedure is `%mark-continuation` and has the same
<tt>_who_</tt> then an existing mark with the same key can be updated or a new mark can be
added, and a tail call can be made to <tt>_thunk_</tt>. Otherwise, a new mark is placed on the
front of the continuation and a normal call is make to <tt>_thunk_</tt>. Note that updating an
existing mark only applies for marks at the front of the continuation.

    (define dynamic-stack '())

    (define (update-mark key val)
        (let ((p (assq key (car dynamic-stack))))
            (if p
                (set-cdr! p val)
                (set-car! dynamic-stack (cons (cons key val) (car dynamic-stack))))))

    (define (%mark-continuation key val thunk)
        (if (eq? (continuation-front-procedure) %mark-continuation)
            (begin
                (update-mark key val)
                (thunk))
            (begin
                (set! dynamic-stack (cons (list (cons key val)) dynamic-stack))
                (let-values ((v (thunk)))
                    (set! dynamic-stack (cdr dynamic-stack))
                    (apply values v))))))

The procedure `continuation-front-procedure` returns the procedure on the front of the
continuation.

    (define (a)
        (define (b)
            (continuation-front-procedure))
        (let ((p (b)))
            (eq? (b) a)))
    => #t

In the actual implementation, `%mark-continuation` is a primitive. Frames on the dynamic stack
are created by calls to `%mark-continuation`. Each frame is an object containing a list of
marks and a location in the continuation.

procedure: `(%dynamic-stack)`<br>
procedure: <tt>(%dynamic-stack _stack_)</tt>

Get and set the dynamic stack.

procedure: <tt>(%dynamic-marks _dynamic_)</tt>

Get the list of marks contained in the <tt>_dynamic_</tt> frame.

    (let ((ml (with-continuation-mark 'key 10
            (%dynamic-marks (car (%dynamic-stack))))))
        ml)
    => ((key . 10))

procedure: <tt>(%find-mark _key_ _default_)</tt>

Find the first mark with <tt>_key_</tt> and return its values; otherwise return
<tt>_default_</tt>.

## Continuations

The implementation of continuations is inspired by these two papers:

Matthew Flatt, Gang Yu, Robert Bruce Findler, and Matthias Felleisen.  _Adding Delimited and
Composable Control to a Production Programming Environment_
[http://www.cs.utah.edu/plt/publications/icfp07-fyff.pdf](http://www.cs.utah.edu/plt/publications/icfp07-fyff.pdf)

Marc Feeley. _A Better API for First-Class Continuations_
[http://www.schemeworkshop.org/2001/feeley.pdf](http://www.schemeworkshop.org/2001/feeley.pdf)

Note that delimited and composable continuations are not yet supported.

procedure: <tt>(%capture-continuation _proc_)</tt>

Capture the current continuation as an object and pass it to <tt>_proc_</tt>.

procedure: <tt>(%call-continuation _cont_ _thunk_)</tt>

Replace the current continuation with <tt>_cont_</tt> and call <tt>_thunk_</tt>. The
continuation of <tt>_thunk_</tt> is <tt>_cont_</tt>.

procedure: <tt>(%abort-dynamic _dynamic_ _thunk_)</tt>

Unwind the current continuation to location of <tt>_dynamic_</tt> and call <tt>_thunk_</tt>.
