## Processes

Note: this code is under active development on the `processes` branch.

This API is a strict subset of the
[Processes API](https://docs.racket-lang.org/reference/subprocess.html) that is part of
[Racket](https://racket-lang.org/). Specifically, process groups are not supported, there is
no way to specify a different set of environment variables for the subprocess, `'exact` command
lines are not supported, and the `shell-execute` procedure is not supported.

`(import (foment base))` to use these procedures.

procedure: <tt>(subprocess _stdout_ _stdin_ _stderr_ _command_ _arg_ _..._)</tt>

Create a new process to execute <tt>_command_</tt> with arguments, <tt>_arg_ _..._</tt>.

If <tt>_stdout_</tt> is an output port, it is used as the standard output for the new process.
Otherwise, <tt>_stdout_</tt> must be `#f`. In this case, a system pipe will be created with the
output end used as the standard output for the new process and the input end returned by
`subprocess` as an input port.

If <tt>_stdin_</tt> is an input port, it is used as the standard input for the new process.
Otherwise, <tt>_stdin_</tt> must be `#f`. In this case, a system pipe will be created with the
input end used as the standard input for the new process and the output end returned by
`subprocess` as an output port.

If <tt>_stderr_</tt> is an output port, it is used as the standard error for the new process.
If <tt>_stderr_</tt> is `'stdout`, then the new process uses standard output as standard error.
Otherwise, <tt>_stderr_</tt> must be `#f`. In this case, a system pipe will be created with the
output end used as the standard error for the new process and the input end returned by
`subprocess` as an input port.

Four values get returned by `subprocess`: the new subprocess; an input port if a system pipe was
created for standard output, otherwise `#f`; an output port if a system pipe was created for
standard input, otherwise `#f`; and an input port if a system pipe was created for standard error,
otherwise `#f`.

All ports returned by `subprocess` must be explicitly closed.

procedure: <tt>(subprocess-wait _subproc_)</tt>

Wait until <tt>_subproc_</tt> terminates.

procedure: <tt>(subprocess-status _subproc_)</tt>

If <tt>_subproc_</tt> has terminated, return its exit code. Otherwise, return `'running`.

procedure: <tt>(subprocess-kill _subproc_ _force?_)</tt>

Mac OS and Unix: if <tt>_force?_</tt> is `#f`, send <tt>_subproc_</tt> an interrupt signal.
Otherwise, kill <tt>_subproc_</tt>.

Windows: if <tt>_force?_</tt> is `#f`, do nothing. Otherwise, kill <tt>_subproc_</tt>.

procedure: <tt>(subprocess-pid _subproc_)</tt>

Return the process identifier for <tt>_subproc_</tt>.

procedure: <tt>(subprocess? _obj_)</tt>

Returns `#t` if <tt>_obj_</tt> is a subprocess and `#f` otherwise.

## Simple Subprocesses

procedure: <tt>(system _command_)</tt>

Use the system shell to execute <tt>_command_</tt>, blocking until the
<tt>_command_</tt> has terminated.
Return `#t` if the <tt>_command_</tt> was success (exited with a status code of
zero). Otherwise, return `#f`.

Standard output for the <tt>_command_</tt> will be `(current-output-port)`, standard input will
be `(current-input-port)`, and standard error will be `(current-error-port)`.

    (define (with-output-to-string proc)
        (let ((port (open-output-string)))
            (parameterize ((current-output-port port)) (proc))
            (get-output-string port)))

    (with-output-to-string (lambda () (system "ls -lh /")))

procedure: <tt>(system* _command_ _arg_ _..._)</tt>

Execute <tt>_command_</tt> with arguments, <tt>_arg_ _..._</tt>, blocking until the
<tt>_command_</tt> has terminated. Otherwise, `system*` is the same as `system`.

procedure: <tt>(system/exit-code _command_)</tt>

Return the status code from <tt>_command_</tt> after it terminates. Otherwise, `system/exit-code`
is the same as `system`.

procedure: <tt>(system*/exit-code _command_ _arg_ _..._)</tt>

Return the status code from <tt>_command_</tt> after it terminates. Otherwise, `system*/exit-code`
is the same as `system*`.

procedure: <tt>(process _command_)</tt>

Use the system shell to execute <tt>_command_</tt> with system pipes connected to the standard
input, output, and error of <tt>_command_</tt>. Five values will be returned:
the input end, as an input port, of the system pipe connected to the standard output of
<tt>_command_</tt>;
an output port connected, via a system pipe, to the standard input of <tt>_command_</tt>;
the process identifier of <tt>_command_</tt>;
an input port connected, via a aystem pipe, to the standard error of <tt>_command_</tt>;
and a control procedure.

The control procedure takes one argument and is used to interact with <tt>_command_</tt>.
An argument of `'status` will return the status of <tt>_command_</tt> as `'running`, `'done-ok`, or
`'done-error`.
An argument of `'exit-code` will return the exit code from <tt>_command_</tt> if it is terminated,
otherwise `#f` if it is still running.
An argument of `'wait` will block until <tt>_command_</tt> is terminated.
An argument of `'interrupt` will send <tt>_command_</tt> an interrupt signal on Unix and Mac OS;
on Windows it does nothing.
An argument of `'kill` will terminated <tt>_command_</tt>.

All ports returned by `process` must be explicitly closed.

procedure: <tt>(process* _command_ _arg_ _..._)</tt>

Execute <tt>_command_</tt> with arguments, <tt>_arg_ _..._</tt>. Otherwise, `process*` is the
same as `process`.

All ports returned by `process*` must be explicitly closed.

procedure: <tt>(process/ports _stdout_ _stdin_ _stderr_  _command_)</tt>

If <tt>_stdout_</tt>, <tt>_stdin_</tt>, and <tt>_stderr_</tt> are all `#f`, the `process\ports` is
identifical to `process`.
If <tt>_stdout_</tt> is an output port, then use it as the standard output for <tt>_command_</tt>;
in this case, the corresponding value in the result list will be `#f` rather than an input port.
If <tt>_stdin_</tt> is an input port, then use it as the standard iput for <tt>_command_</tt>;
in this case, the corresponding value in the result list will be `#f` rather than an output port.
If <tt>_stderr_</tt> is an output port, then use it as the standard error for <tt>_command_</tt>.
If <tt>_stderr_</tt> is `'stdout`, then <tt>_command_</tt> uses standard output as standard error.
In both of these cases, the corresponding value in the result list will be `#f` rather than an
input port.

All ports returned by `process/ports` must be explicitly closed.

procedure: <tt>(process*/ports _out_ _in_ _err_ _command_ _arg_ _..._)</tt>

Execute <tt>_command_</tt> with arguments, <tt>_arg_ _..._</tt>. Otherwise, `process*/ports` is
the same as `process/ports`.

All ports returned by `process*/ports` must be explicitly closed.
