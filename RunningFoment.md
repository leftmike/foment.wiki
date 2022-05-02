Foment works on Windows, Mac OS X, Linux, and FreeBSD.

If you are using Windows, you will need at least Windows Vista for it to work. To see more
Unicode characters, change the font of the console window from a raster font to a TrueType
font.

Foment can be used to run a Scheme program or to interactively read and evaluate Scheme
expressions.

### Running a Program

<tt>foment _option_ _..._ [_--_] _program_ _arg_ _..._</tt>

Compile and run the program in the file named <tt>_program_</tt>. There may be zero or more
options and zero or more arguments.

The <tt>command-line</tt> procedure will return from <tt>_program_</tt> to the end of
command line arguments as a list of strings. The <tt>full-command-line</tt> procedure will
return all of the command line arguments as a list of string.

Use <tt>foment _--help_</tt> to list all available options.

### SRFI 22: Running Scheme Scripts on Unix

To run a Scheme program as a script, put `#! /usr/local/bin/foment` as the first line of the
script. And change the path to wherever that Foment is installed.

If the progam contains a `main` procedure, then it will get called with a list of the
command line arguments to the script. The first element of the list is the name of the script.
The `main` procedure should return an integer which becomes the exit status of the script.

### Running an Interactive Session

<tt>foment _option_ _..._ [_--_] _arg_ ...</tt>

If there is no <tt>_program_</tt> specified or at least one of the options <tt>_-i_</tt>
(<tt>_--interactive_</tt>, <tt>_--repl_</tt>), <tt>_-p_</tt> (<tt>_--print_</tt>), or
<tt>_-e_</tt> (<tt>_--eval_</tt>, <tt>_--evaluate_</tt>) are specified, then foment will
run an interactive session.

### Running in Batch Mode

<tt>foment _option_ _..._ [_--_] _arg_ ...</tt>

If one of the options <tt>_-b_</tt> or <tt>_--batch_</tt> is specified, then foment will run
in batch mode: standard input will be read and treated as a program.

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
