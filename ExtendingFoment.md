## Extending Foment

### Objects

Objects are represented as void pointers: `typedef void * FObject`. Objects can be direct,
meaning that the _value_ of the object is directly stored in the pointer (eg. fixnums, characters,
and booleans). Or objects can be indirect, meaning that the pointer points at the _value_ of the
object (eg. bignums, pairs, strings, etc.). Indirect objects are allocated on the garbage
collected heap.

All objects have a tag indicating their type; for direct objects, the tag is in the low 3 bits
of the pointer. For indirect objects, the tag is part of the object header in the heap.

Direct objects are referred to as immediate, and indirect objects as objects.

All of the direct object tags are currently used (see `FDirectTag` in
[foment.hpp](https://github.com/leftmike/foment/blob/master/src/foment.hpp)). Adding another
direct object type is possible, but it will take some work.

All objects start with a header (see `FObjHdr` in
[foment.hpp](https://github.com/leftmike/foment/blob/master/src/foment.hpp)), located
immediately _before_ the object pointer; see `AsObjHdr`. This header contains the tag,
some flags, and the size of the object. Each slot contains
an object (`FObject`). All slots must be at the beginning of an object so that the garbage
collector can find them.

Every object needs a tag (see the `FIndirectTag` enum in
[foment.hpp](https://github.com/leftmike/foment/blob/master/src/foment.hpp)) and an entry
in `IndirectTypes[]` (which is in
[foment.cpp](https://github.com/leftmike/foment/blob/master/src/foment.cpp)). Each entry
has the name of the type and a procedure to write objects of that type. The order of
tags and entries must match. Add new tags before `FreeTag`.

### Primitives

### Foment Libraries

The foment libraries are the libraries that are built into foment.

### Example

Part of the implementation of
[SRFI 14: Character-set Library](https://srfi.schemers.org/srfi-14/srfi-14.html)
will be used as an example.

Add `CharSetTag` to the `FIndirectTag` enum in
[foment.hpp](https://github.com/leftmike/foment/blob/master/src/foment.hpp). Add an entry
for the new tag to `IndirectTypes[]` in
[foment.cpp](https://github.com/leftmike/foment/blob/master/src/foment.cpp), making sure
to preserve the same order: `{"char-set", WriteCharSet}`. Go back to
[foment.hpp](https://github.com/leftmike/foment/blob/master/src/foment.hpp) and add a
function prototype for `WriteCharSet`.

Create a new file, [charset.cpp](https://github.com/leftmike/foment/blob/master/src/charset.cpp),
and add it to both the Windows
[makefile](https://github.com/leftmike/foment/blob/master/windows/makefile) and the Unix
[makefile](https://github.com/leftmike/foment/blob/master/unix/makefile).

```
#include "foment.hpp"
#include "unicode.hpp"

void WriteCharSet(FWriteContext * wctx, FObject obj)
{
    FCh s[16];
    long_t sl = FixnumAsString((long_t) obj, s, 16);

    wctx->WriteStringC("#<char-set: ");
    wctx->WriteString(s, sl);
    wctx->WriteCh('>');
}
```
