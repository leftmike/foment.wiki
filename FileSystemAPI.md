`(import (foment base))` to use these procedures.

## Windows and Unix

procedure: <tt>(file-size _filename_)</tt>

Return the size of <tt>_filename_</tt> in bytes.  If <tt>_filename_</tt> does not exist, an
error that satifies `file-error?` is signaled.

procedure: <tt>(file-regular? _filename_)</tt>

Return `#t` if <tt>_filename_</tt> is a regular file and `#f` otherwise.

procedure: <tt>(file-directory? _filename_)</tt>

Return `#t` if <tt>_filename_</tt> is a directory and `#f` otherwise.

procedure: <tt>(file-symbolic-link? _filename_)</tt>

Return `#t` if <tt>_filename_</tt> is a symbolic link and `#f` otherwise.

procedure: <tt>(file-readable? _filename_)</tt>

Return `#t` if <tt>_filename_</tt> is readable and `#f` otherwise.

procedure: <tt>(file-writable? _filename_)</tt>

Return `#t` if <tt>_filename_</tt> is writable and `#f` otherwise.

procedure: <tt>(file-stat-mtime _filename_)</tt>

Return when <tt>_filename_</tt> was last modified in seconds since the beginning of time.  If
<tt>_filename_</tt> does not exist, an error that satifies `file-error?` is signaled.

procedure: <tt>(file-stat-atime _filename_)</tt>

Return when <tt>_filename_</tt> was last accessed in seconds since the beginning of time.  If
<tt>_filename_</tt> does not exist, an error that satifies `file-error?` is signaled.

procedure: <tt>(create-symbolic-link _old_path_ _new_path_)</tt>

Create a symbolic link named <tt>_new_</tt>path<tt>_ that points at _</tt>old_path_.  If the
operation fails, an error that satifies `file-error?` is signaled.

procedure: <tt>(rename-file _old_path_ _new_path_)</tt>

Rename file from <tt>_old_</tt>path<tt>_ to _</tt>new_path_, overwriting _new_path_ if it
already exists.  If the operation fails, an error that satifies `file-error?` is signaled.

procedure: <tt>(create-directory _path_)</tt>

Create a directory named <tt>_path_</tt>.  If the operation fails, an error that satifies
`file-error?` is signaled.

procedure: <tt>(delete-directory _path_)</tt>

Delete the directory named <tt>_path_</tt>.  If the operation fails, an error that satifies
`file-error?` is signaled.

procedure: <tt>(list-directory _path_)</tt>

Return the contents of the directory named <tt>_path_</tt> as a list of strings, where each
string is the name of a file contained in the directory. `.` and `..` are not included in the
list.  If the operation fails, an error that satifies `file-error?` is signaled.

procedure: `(current-directory)`<br>
procedure: <tt>(current-directory` _path_)</tt>

Without an argument, the current working directory is returned. With an argument, the current
working directory is set to <tt>_path_</tt>.  If the operation fails, an error that satifies
`file-error?` is signaled.

## Windows Only

procedure: <tt>(file-archive? _filename_)</tt>

Return `#t` if <tt>_filename_</tt> has the archive attribute and `#f` otherwise.

procedure: <tt>(file-system? _filename_)</tt>

Return `#t` if <tt>_filename_</tt> has the system attribute and `#f` otherwise.

procedure: <tt>(file-hidden? _filename_)</tt>

Return `#t` if <tt>_filename_</tt> has the hidden attribute and `#f` otherwise.

## Unix Only

procedure: <tt>(file-executable? _filename_)</tt>

Return `#t` if <tt>_filename_</tt> is executable and `#f` otherwise.
