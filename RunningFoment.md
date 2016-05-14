## Running Foment

Foment works on Windows, Linux, and FreeBSD.

If you are using Windows, you will need at least Windows Vista for it to work. To see more
Unicode characters, change the font of the console window from a raster font to a TrueType
font.

Foment can be used in two modes: program mode and interactive mode. In program mode, Foment
will compile and run a program. In interactive mode, Foment will run an interactive session
(REPL).

### Program Mode

<tt>foment _option_ _..._ _program_ _arg_ _..._</tt>

Compile and run the program in the file named <tt>_program_</tt>. There may be zero or more
options and zero or more arguments.

Everything from <tt>foment</tt> to <tt>_program_</tt> will be concatenated into a single
string; this string will be the <tt>(car (command-line))</tt>. Everything after
<tt>_program_</tt> will be the <tt>(cdr (command-line))</tt>, with each <tt>_arg_</tt> being a
seperate string.

### Options

<tt>-A _directory_</tt>

Append <tt>_directory_</tt> to the library search path.

<tt>-I _directory_</tt>

Prepend <tt>_directory_</tt> to the library search path.

<tt>-X _ext_</tt>

Add <tt>_ext_</tt> as a possible extension for the filename of a library.  See
[UsingLibraries](UsingLibraries).

### Interactive Mode

<tt>foment _option_ _..._ _flag_ ... _arg_ ...</tt><br>
<tt>foment _option_ _..._ _flag_ ...</tt>

Run an interactive session. Any options must be specified before any flags.  If one or more
<tt>_args_</tt> are specified, then at least one flag must be specified; otherwise, Foment will
think the first <tt>_arg_</tt> is a program.

### Flags

<tt>-i</tt>

Run an interactive session.

<tt>-e _expr_</tt>

Evalute <tt>_expr_</tt>.

<tt>-p _expr_</tt>

Print the result of evaluating <tt>_expr_</tt>.

<tt>-l _filename_</tt>

Load <tt>_filename_</tt>.

## Using Foment

As an extension to R7RS, <tt>eval</tt> recognizes <tt>(define-library ...)</tt> and loads it as
a library. This works in an interactive session and when a file is loaded via <tt>load</tt> or
<tt>-l</tt> on the command line.  As a result, you can start developing your program and
libraries all in one file and run it via <tt>-l</tt> on the command line.

## Interactive Session

The REPL uses editline which provides interactive editing of lines of input.

<tt>ctrl-a</tt> : beginning-of-line<br>
<tt>ctrl-b</tt> : backward-char<br>
<tt>ctrl-d</tt> : delete-char<br>
<tt>ctrl-e</tt> : end-of-line<br>
<tt>ctrl-f</tt> : forward-char<br>
<tt>ctrl-h</tt> : delete-backward-char<br>
<tt>ctrl-k</tt> : kill-line<br>
<tt>alt-b</tt> : backward-word<br>
<tt>alt-d</tt> : kill-word<br>
<tt>alt-f</tt> : forward-word<br>
<tt>backspace</tt> : delete-backward-char<br>
<tt>left-arrow</tt> : backward-char<br>
<tt>right-arrow</tt> : forward-char<br>
