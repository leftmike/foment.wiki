These procedures are in addition to the procedures specified by R7RS.
`(import (foment base))` to use these procedures.

## Hash Trees

The implementation of hash trees follows this paper:

Phil Bagwell (2000). Ideal Hash Trees (Report). Infoscience Department, École Polytechnique
Fédérale de Lausanne.  http://infoscience.epfl.ch/record/64398/files/idealhashtrees.pdf

Hash tree indexes must be between `0` inclusive and `#x7ffffff`.

procedure: `(make-hash-tree)`

Return a new hash tree.

procedure: <tt>(hash-tree? _obj_)</tt>

Return `#t` if <tt>_obj_</tt> is a hash tree and `#f` otherwise.

procedure: <tt>(hash-tree-ref _hash-tree_ _index_ _not-found_)</tt>

If a value has been set at <tt>_index_</tt> in <tt>_hash-tree_</tt> return it; otherwise return
<tt>_not-found_</tt>.

procedure: <tt>(hash-tree-set! _hash-tree_ _index_ _value_)</tt>

Set the value of <tt>_index_</tt> in <tt>_hash-tree_</tt> to be <tt>_value_</tt>. A new hash
tree may be returned.

procedure: <tt>(hash-tree-delete _hash-tree_ _index_)</tt>

Remove the value for <tt>_index_</tt> in <tt>_hash-tree_</tt>. A new hash tree may be returned.

procedure: <tt>(hash-buckets-ref _hash-tree_ _index_)</tt>

Return the bucket of <tt>_hash-tree_</tt> at _index_. There will be as many as 64 buckets. Each
bucket will either be another hash tree or a box containing a value in the tree.

procedure: <tt>(hash-buckets-length _hash-tree_)</tt>

Return the number of buckets in <tt>_hash-tree_</tt>; this will be between 1 and 64.

procedure: <tt>(hash-tree-bitmap _hash-tree_)</tt>

Return the bitmap which indicates which slots have values.

procedure: <tt>(hash-tree-copy _hash-tree_)</tt>

Return a complete copy of <tt>_hash-tree_</tt>; the contents of the boxes will be shared
between the two hash trees.
