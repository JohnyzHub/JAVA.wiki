1 byte = 8 bits
<br>
int 10 = 1   0   1   0
         2^3 2^2 2^1 2^0

### left shift <<

10 << 2 : 10 left shift by 2. That means discard 2 left most bits and fill the 2 right most bits with zeros.
<br> 10 is 0 0 0 0 1 0 1 0
<br> left shift by 2 becomes 0 0 1 0 1 0 0 0 = 8 + 32 = 40
<br> The same thing can be obtained by 10*(2^2) = 10*4 = 40

### Right shift <<
10 >> 2 : 10 right shift by 2. That means discard 2 right most bits and fill the 2 left most bits with zero.
<br> 10 is 0 0 0 0 1 0 1 0
<br> right shift by 2 becomes 0 0 0 0 0 0 1 0 = 2
<br> The same thing can be obtained by 10/(2^2) = 10/4 = 2 (takes definite positive number from 2.5 ie 2)


