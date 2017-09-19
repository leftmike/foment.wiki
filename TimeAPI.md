`(import (foment base))` to use these procedures.

## Time

procedure: `(process-times)`

Returns a list of user time, system time, user time spent in garbage collection, and system time
spent in garbage collection. These are all CPU times in milliseconds and are since the last time
that `process-times-reset!` was called or since process startup.

procedure: `(process-times-reset!)`

Reset the timing information returned by `process_times` to zero.

procedure: <tt>(time-apply _proc_ _lst_)</tt>

Collect timing information about applying _proc_ to _lst_. Four values are returned: a list of
result(s) from applying _proc_ to _lst_, the number of milliseconds of CPU time used, the number
of milliseconds of real time, and the number of milliseconds of CPU time spent in garbage
collect.

procedure: <tt>(time _expr_ _expr_ _..._)</tt>

Report timing information from `time-apply` to the current output port and return the result(s)
of the last _expr_.
