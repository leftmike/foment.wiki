## Processes

This API is very close to the [Chicken Scheme](https://wiki.call-cc.org/)
module [(chicken process)](https://wiki.call-cc.org/man/5/Module%20%28chicken%20process%29);
differences are noted below.

`(import (foment base))` or `(import (chicken process))` to use these procedures.

procedure: <tt>(process-execute _pathname_)</tt><br>
procedure: <tt>(process-execute _pathname_ _arguments_)</tt><br>
procedure: <tt>(process-execute _pathname_ _arguments_ _environment_)</tt><br>
procedure: <tt>(process-execute _pathname_ _arguments_ _environment_ _exact_)</tt>

Run a new process, specified by <tt>_pathname_</tt>, replacing the current process. Use
<tt>_arguments_</tt> to pass a list of arguments to the new process; do *not* include the
filename part of <tt>_pathname_</tt> in the list. Use <tt>_environment_</tt> to pass a new
environment to the new process; it must be a list of the form
<tt>((_name_ . _value_) _..._)</tt> where <tt>_name_</tt> and <tt>_value_</tt> are both strings.

If <tt>_environment_</tt> is specified, then <tt>execve(3)</tt> will be used to start the new
process; otherwise, <tt>execvp(3)</tt> will be used. Note that <tt>execvp(3)</tt> respects the
current setting of the `PATH` environment variable while <tt>execve(3)</tt> does not.

On Windows, each argument which contains whitespace will be wrapped with quotes, unless
<tt>_exact_</tt> is specified and is `#t`. On Unix, <tt>_exact_</tt> is ignored.

procedure: <tt>(process-fork)</tt><br>
procedure: <tt>(process-fork _thunk_)</tt>

Fork a new child process. If <tt>_thunk_</tt> is not specified, then return `0` in the child
and child process's PID in the current process which made the call to `process-fork`.
If <tt>_thunk_</tt> is specified, then the child process will call <tt>_thunk_</tt> and exit
when it returns.

On Windows, this procedure is not supported and will always raise an exception.

*unimplemented* procedure: <tt>process-run</tt>

procedure: <tt>(process-signal _pid_)</tt><br>
procedure: <tt>(process-signal _pid_ _signal_)</tt>

Use `kill(2)` to send <tt>_signal_</tt> to the process with <tt>_pid_</tt>; if <tt>_signal_</tt>
is not specified, then use `signal/term`.

*unimplemented* procedure: <tt>process-spawn</tt>

procedure: <tt>(process-wait)</tt><br>
procedure: <tt>(process-wait _pid_)</tt><br>
procedure: <tt>(process-wait _pid_ _nohang_)</tt>

If <tt>_pid_</tt> is specified, wait until that child process has terminated; otherwise, wait until
any child process has terminated. Three values will be returned: the PID of the terminated child
process, `#t` if the child process exited normally and `#f` if the child process terminated
because of a signal, and either the exit status or signal number.

If <tt>_nohang_</tt> is specified and is `#t`, don't wait: if no child process (or the specific
child process) has terminated, then `0` will be returned for the PID.

