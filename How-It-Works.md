# Number of Codewords

There are 9075135300 36-bit words with 18 bits set. This includes words like 0xffffc0000 and 0x00003ffff, which if transmitted alternately would have runs of 36 bits, which could be long enough to lose sync with a badly adjusted clock. (A LEO satellite travels at c/38400, which isn't fast enough to cause such a problem.)

We need only to encode 4294967296 plaintext words plus short words (about 17M), control words, and idle codewords, so I reduced the run length and number of codewords by using five seven-bit groups (called letters), each having at least 2 zeros and at least 2 ones, and a parity bit. There are 21 letters with 2 ones, 35 with 3 ones, 35 with 4 ones, and 21 with 5 ones.

All four of these numbers are divisible by 7, so the five letters can encode 16807 base-7 numbers. 16384 is enough for binary, so I found a set of criteria that reduces it to 16384 and eliminates 00000, which I then used for the idle codewords.

| Pattern | Permutations | Column combinations |
| ------- | ------------ | ------------------- |
| 43434   | 10           | 3125                |
| 33435   | 20           | 1875                |
| 43425   | 60           | 1125                |
| 33525   | 30           | 675                 |
| 42525   | 30           | 405                 |
