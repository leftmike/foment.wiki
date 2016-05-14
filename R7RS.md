## R7RS

All of [http://trac.sacrideo.us/wg/raw-attachment/wiki/WikiStart/r7rs.pdf R7RS] is supported.

----

procedure: `(exit)`
<br>procedure: `(exit` _obj_`)`

Runs all outstanding `dynamic-wind` _after_ procedures for the current thread and terminates
the running program. See `exit-thread` to exit the current thread without terminating the running
program.
