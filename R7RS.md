## R7RS

All of [R7RS](http://trac.sacrideo.us/wg/raw-attachment/wiki/WikiStart/r7rs.pdf) is supported.

----

procedure: <tt>(exit)</tt>
<br>procedure: <tt>(exit _obj_)</tt>

Runs all outstanding `dynamic-wind` _after_ procedures for the current thread and terminates
the running program. See `exit-thread` to exit the current thread without terminating the running
program.
