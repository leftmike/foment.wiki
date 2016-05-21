These are extensions to R7RS.

procedure: <tt>(interaction-environment _import-set_ _..._)</tt>

The procedure `interaction-environment` can be passed one or more <tt>_import-set_</tt>s. A
mutable environment will be returned containing the bindings specified by the
<tt>_import-set_</tt>s.

procedure: <tt>(eval _expr_ _env_)</tt><br>
procedure: <tt>(load _filename_)</tt><br>
procedure: <tt>(load` _filename_ _env_)</tt>

These procedures will recognize `define-library` forms and define the specified library. This
means that you can define libraries in interactive sessions and load them using `load` and the
command line options `-l` or `--load`.

library declaration: <tt>(aka _library-name_)</tt>

Declare <tt>_library-name_</tt> as an additional name for a library.
