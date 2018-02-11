The FONT.BIN consists out of 3302 symbols from the Shift-JIS Encoding,
which are indexed at the start and at the end there are binary 16x16 bitmaps (256 Bits/32 Bytes) for each symbol.

Instead of using the standard romanji Shift-JIS characters, we use those 16x16 bitmaps and squeeze 2 characters inside of them to make it look better and use less space.

Of course, because of this there are limited possibilities for 2 character combinations, so we don't know yet if this will work for a full translation.