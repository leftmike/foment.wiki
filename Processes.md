## Processes

Note: this code is under active development on the `processes` branch.

This API is very close to the
[Processes API](https://docs.racket-lang.org/reference/subprocess.html)
that is part of [Racket](https://racket-lang.org/).

`(import (foment base))` to use these procedures.

procedure: <tt>(subprocess _stdout_ _stdin_ _stderr_ _command_ _arg_ _..._)</tt>

procedure: <tt>(subprocess-wait _subproc_)</tt>

procedure: <tt>(subprocess-status _subproc_)</tt>

procedure: <tt>(subprocess-kill _subproc_ _force?_)</tt>

procedure: <tt>(subprocess-pid _subproc_)</tt>

procedure: <tt>(subprocess? _obj_)</tt>
