**CAVEAT:** What are these `b`s prepended to the quotes? Python's default string representation (e.g., "AAA") is [_Unicode_](https://en.wikipedia.org/wiki/Unicode), an international encoding standard designed to represent all characters known to humanity: from the good old ABCs (_see the [Latin alphabet](https://en.wikipedia.org/wiki/Latin_alphabet)_) to the Arabic and Cyrillic scripts (to name a few). First published in the 1990s, Unicode now supports a massive set of symbols from "A" to "💩"; when this text was written, Unicode encompassed 154,998 characters!

Unfortunately, a single byte of 8 bits can only hold `2**8 == 256` different values, which is enough for ASCII to encode basic English text (a-z, 0-9, punctuation, etc.), but not enough for Unicode. Unicode is _encoded_ using different encodings, such as the [UTF-8](https://en.wikipedia.org/wiki/UTF-8) we mentioned earlier. UTF-8 is designed to be backwards-compatible with ASCII: "A" is just 0x41; something like "💩" is _four_ bytes: `f0 9f 92 a9`!
Basically, `ASCII` is a character encoding standard for `The Latin Alphabet` and `UTF-8` is a character encoding standard for `Unicode`. In the same way that the Latin alphabet is a subset of Unicode, ASCII is a subset of UTF-8. Wild.

Anyway, Python strings (including what you get from `input()`) represent text as Unicode, while some helpful functions, such as `strxor`, expect and return _bytes_. You can create a bytes object directly as I did above, by prepending your quotes with `b` (for **b**ytes) and using ASCII or hex encoding (e.g., `b"AAA"` and `b"A\x41\x41"` are equivalent). You can also _encode_ a Unicode string into bytes using UTF-8, as in `"AAA".encode() == b"AAA"` or `"💩".encode() == b"\xf0\x9f\x92\xa9"`, and _decode_ the resulting bytes back into Unicode strings: `b"AAA".decode() == "AAA"` or `b"\xf0\x9f\x92\xa9".decode() == "💩"`.

strxor(b'',b'')

hacker@cryptography~xoring-ascii-strings:/challenge$ ./run
!#$%&() bgjklmnopqBGJKLMNOPQ
Challenge number 1...
- Encrypted String: CdNnLfkQli
- XOR Key String: $)%%&)%!#%
- Decrypted String? gMkKjONpOL
Correct! Moving on.
Challenge number 2...
- Encrypted String: nnlDLCixpG
- XOR Key String: $!!&#$%)!(
- Decrypted String? JOMbogLQQo
Correct! Moving on.
Challenge number 3...
- Encrypted String: edWFHEOnnJ
- XOR Key String: )#&$%)()#$
- Decrypted String? LGqbmlgGMn
Correct! Moving on.
Challenge number 4...
- Encrypted String: HenMgOKcbn
- XOR Key String: %(!&)($!(!
- Decrypted String? mMOkNgoBJO
Correct! Moving on.
Challenge number 5...
- Encrypted String: qmkfnNjjyD
- XOR Key String: !#&($%&$)#
- Decrypted String? PNMNJkLNPg
Correct! Moving on.
Challenge number 6...
- Encrypted String: HUtehObgBM
- XOR Key String: %$%)#!)%)#
- Decrypted String? mqQLKnKBkn
Correct! Moving on.
Challenge number 7...
- Encrypted String: hiISoMkHjl
- XOR Key String: $&%#%#!&$#
- Decrypted String? LOlpJnJnNO
Correct! Moving on.
Challenge number 8...
- Encrypted String: NNLNNtbMYN
- XOR Key String: #$&$#%(!($
- Decrypted String? mjjjmQJlqj
Correct! Moving on.
Challenge number 9...
- Encrypted String: UKFQcNeleD
- XOR Key String: %%!!(!)#)(
- Decrypted String? pngpKoLOLl
Correct! Moving on.
You have mastered XORing ASCII! Your flag:
pwn.college{IFtIs02OKR7mcafijxnPK7Nh8IB.QX5IzN5wyMwkDM2EzW}

hacker@cryptography~xoring-ascii-strings:/challenge$ 