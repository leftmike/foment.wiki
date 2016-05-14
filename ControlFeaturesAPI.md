`(import (foment base))` to use these procedures.

## Continuations

procedure: <tt>(call-with-continuation-prompt _proc_ _prompt-tag_ _handler_ _arg_ _..._)</tt>

Mark the current continuation with <tt>_prompt-tag_</tt> and apply <tt>_proc_</tt> to
<tt>_arg_</tt> <tt>_..._</tt>.

Within the dynamic extent of <tt>_proc_</tt> if `abort-current-continuation` is called with
<tt>_prompt-tag_</tt> then the continuation is reset to the closest <tt>_prompt-tag_</tt> mark,
<tt>_handler_</tt> is applied to the <tt>_val_</tt> <tt>_..._</tt> passed to
`abort-current-continuation`. And the result of `call-with-continuation-prompt` is the result
of <tt>_handler_</tt>.

Otherwise, <tt>_proc_</tt> returns normally and the result of `call-with-continuation-prompt`
is the result of <tt>_proc_</tt>.

If <tt>_prompt-tag_</tt> is the default prompt tag, then <tt>_handler_</tt> must be
`default-prompt-handler`.

procedure: <tt>(abort-current-continuation _prompt-tag_ _val_ _..._)</tt>

Reset the continuation to the nearest <tt>_prompt-tag_</tt> mark. Apply <tt>_handler_</tt>
(from `call-with-continuation-prompt`) to the <tt>_val_</tt> <tt>_..._</tt>.

If aborting to the default prompt tag, pass a thunk as the <tt>_val_</tt> <tt>_..._</tt>.

procedure: `(default-prompt-tag)`<br>
procedure: `(default-continuation-prompt-tag)`

Return the default prompt tag. The start of the continuation for every thread has a mark for the
default prompt tag.

procedure: default-prompt-handler

`default-prompt-handler` reinstalls the mark for the default prompt tag and calls the thunk.

    (define (default-prompt-handler proc)
        (call-with-continuation-prompt proc (default-prompt-tag) default-prompt-handler))

## Continuation Marks

A continuation mark consists of a key and a value.

syntax: <tt>(with-continuation-mark _key_ _val_ _expr_)</tt>

The front of the continuation is marked with <tt>_key_</tt> and <tt>_val_</tt>. If the front of
the continuation already contains a mark with <tt>_key_</tt> then it is updated to have
<tt>_val_</tt> as its value. Otherwise, a new mark is added for <tt>_key_</tt> and
<tt>_val_</tt>. If the front of the continuation already has any marks, irrespective of what
keys those marks contain, then <tt>_expr_</tt> is called in the tail position.

    (with-continuation-mark 'key 1
        (with-continuation-mark 'key 2
            (with-continuation-mark 'key 3
                (current-continuation-marks))))
    => ((key . 3))

    (define (count n m)
        (if (= n m)
            (current-continuation-marks)
            (let ((r (with-continuation-mark 'key n (count (+ n 1) m))))
                r)))
    (count 0 4) => (((key . 3)) ((key . 2)) ((key . 1)) ((key . 0)))

procedure: `(current-continuation-marks)`

Return all marks for the current continuation as a list of lists of marks.  Each mark consists
of a pair: <tt>(_key_ . _value_)</tt>. The lists of marks are ordered from front to back (inner
to outer).

## Notify and Control-C

procedure: <tt>(with-notify-handler _handler_ _thunk_)</tt>

Execute <tt>_thunk_</tt>. If any notifications happen in the dynamic extent of <tt>_thunk_</tt>
then <tt>_handler_</tt> will be called.

procedure: <tt>(set-ctrl-c-notify! _disposition_)</tt>

<tt>_disposition_</tt> must be `exit`, `ignore`, or `broadcast`. If <tt>_disposition_</tt> is
`exit`, then the program will exit when ctrl-c is pressed. If <tt>_disposition_</tt> is
`ignore`, then ctrl-c will be ignored. If <tt>_disposition_</tt> is `broadcast`, then call
every notify <tt>_handler_</tt> for every thread with `sigint` as the argument.
