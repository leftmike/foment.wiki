These procedures are in addition to the procedures specified by R7RS.
`(import (foment base))` to use these procedures.

## Procedure Properties

procedure: <tt>(procedure-property _proc_ _key_)</tt><br>
procedure: <tt>(procedure-property _proc_ _key_ _default_)</tt>

Return the value associated with <tt>_key_</tt> in the properties of <tt>_proc_</tt>. If there
is no value associated <tt>_key_</tt> then either <tt>_default_</tt>, if supplied, or `#f` is
returned. <tt>_proc_</tt> must be a procedure.

procedure: <tt>(set-procedure-property! _proc_ _key_ _value_)</tt>

Set the value of associated with <tt>_key_</tt> in the properties of <tt>_proc_</tt> to be
<tt>_value_</tt>. <tt>_proc_</tt> must be a procedure.

## Assignments

syntax: <tt>(set!-values (_var_ _..._) _expr_)</tt>

<tt>_expr_</tt> is evaluated and must return as many values as there are <tt>_var_</tt>s. Each
<tt>_var_</tt> is set to the corresponding value returned by <tt>_expr_</tt>.

<!---
== Syntax ==

procedure: `(syntax` _expr_`)`

Return the expansion of _expr_. `syntax` and `unsyntax` are best used together.

procedure: `(unsyntax` _expr_`)`

Return _expr_ converted to datum.

{{{
(unsyntax (syntax '(when (not (null? lst)) (write "not null"))))
=> (#<syntax: if> (not (null? lst)) (#<syntax: begin> (write "not null")))
}}}
--->

## Exceptions

Error objects contains type, who, message, and irritants fields. Type is a symbol, typically
one of `error`, `assertion-violation`, `implementation-restriction`, `lexical-violation`,
`syntax-violation`, or `undefined-violation`. Who is a symbol, typically which procedure raised
the exception. Message is a string explaining the error to be displayed to the user. Irritants
is a list of additional context for the error.

procedure: <tt>(error-object-type _error-object_)</tt>

Return the `type` field of <tt>_error-object_</tt>.

procedure: <tt>(error-object-who _error-object_)</tt>

Return the `who` field of <tt>_error-object_</tt>.

procedure: <tt>(error-object-kind _error-object_)</tt>

Return the `kind` field of <tt>_error-object_</tt>.

procedure: <tt>(full-error _type_ _who_ _kind_ _message_ _obj_ _..._)</tt>

Raise an exception by calling raise on a new error object. The procedure `error` could be
defined in terms of `full-error` as follows.

    (define (error message . objs)
        (apply full-error 'assertion-violation 'error #f message objs))

## Libraries

procedure: `(loaded-libraries)`

Return the list of loaded libraries.

procedure: `(library-path)`

Return the library path. The command line options, `-A` and `-I`, and the environment variable
`FOMENT_LIBPATH` can be used to add to the library path.

## Miscellaneous

procedure: <tt>(random _k_)</tt>

Return a random number between 0 and <tt>_k_ - 1</tt>.

procedure: <tt>(full-command-line)</tt>

Return the full command line as a list of strings. <tt>command-line</tt> returns after all
options have been removed.

## Configuration

procedure: <tt>(config)</tt>

Returns a list of configuration options.

procedure: <tt>(set-config! _option_ _value_)</tt>

Only some configuration options are settable at runtime; some are only settable as command line
options. Set <tt>_option_</tt> to <tt>_value_</tt>; an exception will be raised if
<tt>_option_</tt> is not settable at runtime.
