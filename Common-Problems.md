# Corrupted Images
## RAR/CBR archives
There is a known bug in the rar package where images larger than ``RAR_CHUNK_BUFFER_SIZE`` will become corrupt.  
Looks like the maintainer is MIA.

For more information: https://bugs.php.net/bug.php?id=76592

## ZIP/CBZ archives
If the archive uses LZMA compression, then you're out of luck.  
``libzip``, which is used by PHP's zip package, does **not** support LZMA.
