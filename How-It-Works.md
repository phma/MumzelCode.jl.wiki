# Number of Codewords

There are 9075135300 36-bit words with 18 bits set. This includes words like 0xffffc0000 and 0x00003ffff, which if transmitted alternately would have runs of 36 bits, which could be long enough to lose sync with a badly adjusted clock. (A LEO satellite travels at c/38400, which isn't fast enough to cause such a problem.)

We need only to encode 4294967296 plaintext words plus short words (about 17M), control words, and idle codewords, so I reduced the run length and number of codewords by using five seven-bit groups (called letters), each having at least 2 zeros and at least 2 ones, and a parity bit. There are 21 letters with 2 ones, 35 with 3 ones, 35 with 4 ones, and 21 with 5 ones.

All four of these numbers are divisible by 7, so the five letters can encode 16807 base-7 numbers. 16384 is enough for binary, so I found a set of criteria that reduces it to 16384 and eliminates 00000, which I then used for the idle codewords. The last two columns are doubled because every codeword can have all its bits flipped to make another codeword.

| Pattern           | Permutations | Column combinations | Using all 16807 | Using 16384 |
| ----------------- | -----------: | ------------------: | --------------: | ----------: |
| 43434             | 10           | 3125                | 1050437500      | 1024000000  |
| 33435             | 20           | 1875                | 1260525000      | 1228800000  |
| 43425             | 60           | 1125                | 2268945000      | 2211840000  |
| 33525             | 30           | 675                 | 680683500       | 663552000   |
| 42525 (not used)  | 30           | 405                 | 408410100       | 398131200   |

# Idle Codewords

When the transmitter has no data to send, it sends the idle codewords alternately. They are 0xfc5555560 and 0x03555559f, which are sent little-endian as 000001101010101010101010101000111111 and 111110011010101010101010101011000000 respectively. Since 1100000, 0000011, and 0101010 are on row 0 of the letter table, but 1000000, 0000000, and 0000001 are on row 7, which is never used to encode anything, a framing error of idle codewords is guaranteed to have a row-7 letter opposite two row-0 letters. The receiver notices this and changes the bit counter to synchronize.

The idle sequence is designed to have a strong component at half the bit rate, which can be used to synchronize the clock.

The first 8 and last 8 bits of the idle codewords differ, but the middle 20 bits are the same. This enables the receiver to recognize that the signal is received upside-down, which can happen with some kinds of radio modulation. The receiver then inverts all received data bits.