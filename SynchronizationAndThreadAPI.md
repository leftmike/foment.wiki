`(import (foment base))` to use these procedures.

## Threads

procedure: `(current-thread)`

Returns the current thread.

procedure: <tt>(thread? _obj_)</tt>

Returns `#t` if <tt>_obj_</tt> is a thread, otherwise returns `#f`.

procedure: <tt>(run-thread _thunk_)</tt>

A new thread will be returned. The new thread will execute <tt>_thunk_</tt> which is a
procedure taking no arguments.

procedure: <tt>(exit-thread _obj_)</tt>

Runs all outstanding `dynamic-wind` <tt>_after_</tt> procedures for the current thread.  If the
current thread is the only thread, then the running program is terminated. Otherwise, only the
current thread is terminated.

procedure: <tt>(emergency-exit-thread _obj_)</tt>

Terminate the current thread.

procedure: <tt>(sleep _k_)</tt>

Sleep for <tt>_k_</tt> milliseconds.

## Exclusives

procedure: <tt>(exclusive? _obj_)</tt>

Returns `#t` if <tt>_obj_</tt> is an exclusive, otherwise returns `#f`.

procedure: `(make-exclusive)`

Returns a new exclusive.

procedure: <tt>(enter-exclusive _exclusive_)</tt>

Wait, if necessary, until the <tt>_exclusive_</tt> is available, and then enter it. Only a
single thread at a time may enter the <tt>_exclusive_</tt>. The wait for the _exclusive_ could
be potentially indefinate.

Exclusives may be entered recursively. For the <tt>_exclusive_</tt> to become available,
`leave-exclusive` must be called once for ever call to `enter-exclusive`.

procedure: <tt>(leave-exclusive _exclusive_)</tt>

Leave the <tt>_exclusive_</tt> and make it available. Another thread may enter it.

procedure: <tt>(try-exclusive _exclusive_)</tt>

Attempt to enter the <tt>_exclusive_</tt> without waiting. If the <tt>_exclusive_</tt> is
entered return `#t`, otherwise return `#f`.

syntax: <tt>(with-exclusive _exclusive_ _expr1_ _expr2_ _..._)</tt>

Enter the <tt>_exclusive_</tt>, evaluate the expressions <tt>_expr1_</tt> <tt>_expr2_</tt>
<tt>_..._</tt>, and leave the <tt>_exclusive_</tt>.  The <tt>_exclusive_</tt> will be entered
when the execution of the expressions begin and when a capture continuation is invoked.  The
<tt>_exclusive_</tt> will be left whether the expressions return normally or by an exception
being raised or by a capture continuation being invoked.

## Conditions

procedure: <tt>(condition? _obj_)</tt>

Returns `#t` if <tt>_obj_</tt> is an condition, otherwise returns `#f`.

procedure: `(make-condition)`

Returns a new condition.

procedure: <tt>(condition-wait _condition_ _exclusive_)</tt><br>
procedure: <tt>(condition-wait _condition_ _exclusive_ _timeout_)</tt>

Leave <tt>_exclusive_</tt> and wait on <tt>_condition_</tt>. This is done atomically. When
`condition-wait` returns the <tt>_exclusive_</tt> will have been entered. Conditions are
subject to wakeups not associated with an explicit wake. You must recheck a predicate when
`condition-wait` returns.

If <tt>_timeout_</tt> is specified, then return when either the wait completes or the timeout
has elapsed. If the wait completes, return `#t` otherwise return `#f`. The <tt>_timeout_</tt>
is a relative number of seconds or an absolute time; see
[SRFI 18](https://srfi.schemers.org/srfi-18/srfi-18.html).

procedure: <tt>(condition-wake _condition_)</tt>

Wake one thread waiting on <tt>_condition_</tt>.

procedure: <tt>(condition-wake-all _condition_ )</tt>

Wake all threads waiting on <tt>_condition_</tt>.

## Example

Conditions and exclusives are used to implement a mailbox. One or more producer threads put
items into the mailbox and one or more consumer threads get items out of the mailbox.

    (define not-empty (make-condition))
    (define not-full (make-condition))
    (define lock (make-exclusive))
    (define mailbox #f)
    (define mailbox-full #f)
    (define next-item 1)
    (define last-item 100)

    (define (producer)
        (sleep (random 100))
        (enter-exclusive lock)
        (let ((item next-item))
            (define (put item)
                (if mailbox-full
                    (begin
                        (condition-wait not-full lock)
                        (put item))
                    (begin
                        (set! mailbox item)
                        (set! mailbox-full #t)
                        (leave-exclusive lock)
                        (condition-wake not-empty))))
            (set! next-item (+ next-item 1))
            (if (> next-item last-item)
                (leave-exclusive lock) ; All done.
                (begin
                    (put item)
                    (producer)))))

    (define (consumer)
        (define (get)
            (if mailbox-full
                (begin
                    (set! mailbox-full #f)
                    (let ((item mailbox))
                        (condition-wake not-full)
                        (leave-exclusive lock)
                        item))
                (begin
                    (condition-wait not-empty lock)
                    (get))))
        (enter-exclusive lock)
        (let ((item (get)))
            (write item)
            (display " ")
            (consumer)))

    (run-thread producer)
    (run-thread producer)
    (run-thread consumer)
    (run-thread consumer)
    (run-thread consumer)
    (run-thread consumer)

    (sleep 4000)
    (display "
    ")

## SRFI 18: Multithreading support

`(import (srfi 18))` to use
[SRFI 18](https://srfi.schemers.org/srfi-18/srfi-18.html). It is supported with the following
exceptions.

* The primordial thread is not special. Allowing it to return will terminate the process,
but using `exit-thread` to end it will not.

* Mutex state is not tracked and `mutex-lock!` with a <tt>_timeout_</tt> (or <tt>_thread_</tt>)
arguments are not supported.
