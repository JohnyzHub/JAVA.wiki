1 byte = 8 bits

       int 10 = 1   0   1   0
                2^3 2^2 2^1 2^0 = 8+0+2+0=10

### Bit manipulation

Lets see the bits of a series of numbers
<br>1 = 0 0 0 1
<br>2 = 0 0 1 0
<br>3 = 0 0 1 1
<br>4 = 0 1 0 0
<br>5 = 0 1 0 1
<br>6 = 0 1 1 0
<br>7 = 0 1 1 1
<br>8 = 1 0 0 0


If we notice the bits of a series of numbers, we can obtain the below analogy:
* If we add 1 to any given number, the right most 0 bit is changing to 1 and all the preceding bits becoming 0 (if any exist)
 
  Eg:  4 = 0 1 0 0, adding 1 becomes 0 1 0 1 = 5 // the right most 0 changed to 1 and there are no preceding bits in this example
<br>$~~~~~$ 5 = 0 1 0 1, adding 1 becomes 0 1 1 0 = 6 // the right most 0 changed to 1 and the preceding bit 1 changed to zero.
<br>$~~~~~$ 7 = 0 1 1 1, adding 1 becomes 1 0 0 0 = 8 // the right most 0 changed to 1 and all the preceding 1 bits changed to zero.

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

### Signed integer

By default signed integer is 32 bit and it ranges between -2^(n-1) to (2^(n-1) - 1)
<br>positive number 5 representation is 00000000 00000000 00000000 00000101
<br>The left most bit represents the sign of the integer. In the above example the left most bit is 0.
<br>0 represents positive and 1 represents negative.

Below are the steps to apply bitwise not (~) to the signed positive number 5, 
<br>Step1: 5: 00000000 00000000 00000000 00000101
<br>Step2: Alter the bits. 11111111 11111111 11111111 11111010
<br>Step3: Identify the first occurrence of 1 from right side and flip the bits from the next position onwards till the last but one bit.
<br>It becomes 10000000 00000000 00000000 00000110 = 6.
<br>Hence the negate of signed positive number 5 is -6.

### Un-signed integer

By default unsigned integer is 32 bit and it ranges between 0 to 2^(n-1)
<br>The number 5 representation is 00000000 00000000 00000000 00000101

Below are the steps to apply bitwise not (~) to the unsigned number 5, 
<br>Step1: 5: 00000000 00000000 00000000 00000101
<br>Step2: Alter the bits. 11111111 11111111 11111111 11111010 = 4294967290
<br>Hence the negate of un-signed number 5 is a large number 4294967290.

### check if ith bit is set

A bit is said to be set if it is 1.
<br>Eg: Check if third bit is set or not in number 13
<br> n = 13: 1 1 0 1 , the position we should check is 3 from right side.
<br>To verify this we should use the bit mask: 1 << (i-1). 
<br>For this example the mask becomes 1 << 2: 0 1 0 0
<br>Apply the bit-wise & operation to the given number and the mask.

       1 1 0 1
     & 0 1 0 0
     _______________
       0 1 0 0

As the resulted third bit is 1, the answer is yes. The third bit in number 13 is a set bit.

### Set the ith bit of a given number

In this exercise, we want to set the bit at the ith position in the given number
<br>Eg: Set second bit in number 13
<br> n = 13: 1 1 0 1 , the position we should check is 2 from right side.
<br>To verify this we should use the bit mask: 1 << (i-1). 
<br>For this example the mask becomes 1 << 1: 0 0 1 0
<br>Apply the bit-wise | operation to the given number and the mask.

       1 1 0 1
     | 0 1 0 0
     _______________
       1 1 1 1 (= 15)

This sets the bit of a number at a given position. 1 1 0 1 became 1 1 1 1

### Clear the ith bit of a given number

In this exercise, we want to clear the bit at the ith position in the given number
<br>Eg: Clear fourth bit in number 13
<br> n = 13: 1 1 0 1 , the position we should check is 4 from right side.
<br>To verify this we should use the bit mask: 1 << (i-1). 
<br>For this example the mask becomes 1 << 3: 1 0 0 0
<br>Negate the mask: 0 1 1 1
<br>Apply the bit-wise & operation to the given number and the resulted mask.

       1 1 0 1
     & 0 1 1 1
     _______________
       0 1 0 1 (= 5)

This clears the bit of a number at a given position. 1 1 0 1 became 0 1 0 1

### Clear the last set bit of a given number

In this exercise, we want to clear the last set bit in the given number.
<br>Eg: n = 13: 1 1 0 1 , the last set bit is located at first position from right side.
<br>If the last set bet is cleared, the result should be 1 1 0 0
<br>To verify this we should use the formula n & (n-1)
<br>For this example n=13 and n-1=12 : 1 1 0 0
<br>Apply the bit-wise & operation between these numbers.

       1 1 0 1
     & 1 1 0 0
     _______________
       1 1 0 0 (= 12)

This clears the last set bit of a given position. 1 1 0 1 became 1 1 0 0

### Find the position of a last set bit of a given number

<br>Eg: n = 13: 1 1 0 1 , the last set bit is located at first position from right side.
<br>To verify this we should use the formula 1+(log 2 ^ (n & ~(n-1)))
<br>For this example n=13 and n-1=12 : 1 1 0 0, ~(n-1): 0 0 1 1
<br>Apply the bit-wise & operation between these numbers.

       1 1 0 1
     & 0 0 1 1
     _______________
       0 0 0 1 (= 2^0 = 1)

1+(log 2 ^(2^0)) = 1+(0 log 2^2) = 1+0 =1
<br>This indicates that the last set bit of a given position in 1 1 0 1 is at position 1 from right side.

### Find a given number is even or odd

We know that a number is even number if it is divisible by 2.
Eg: 8 is even number and we can verify this by any of the below procedures
<br> 8%2 = 0, (8/2)*2 = 8

There is another way to identify the same, using right shift by 1 and left shift by 1. 
<br>See the below steps for number 8 = 1 0 0 0 
<br>Step1: Right shift by 1. That means 8>>1 ==> 0 1 0 0 = 4
<br>Step2: Left shift by 1. 4<<1 ==> 1 0 0 0 ==> 8
<br>The final result is 8. The final result will be the same number in case of even number. 

The final result will be a different number for odd numbers. Lets apply this logic to number 9 = 1 0 0 1
<br>Step1: Right shift by 1. That means 9>>1 ==> 0 1 0 0 = 4
<br>Step2: Left shift by 1. It becomes 4<<1 ==> 1 0 0 0 ==> 8
<br>The final result is 8, this is not equals to 9. 
<br>Hence, we can easily verify whether a number is even number using shift operators.

### Find a given number is power of 2, LC#231

The numbers 2, 4, 8, 16 etc can be represented in power of 2, in the order 2^1, 2^2, 2^3, 2^4 etc.
<br>The numbers 3, 5, 6, 7, 9, 10, 11, 12 etc can not be represented in the power of 2.
<br>One way of verifying this is dividing the number by 2 repeatedly as shown in the below code

        int i = 8;  
        while((i%2) == 0) {
          i = (i/2);
        }
        return (i==1);// at the end i becomes 1 if it is power of 2.

The same test can be done using the bit-wise operation in much simpler way.
<br>First thing to notice is that the bits in the number that is power of 2, contains just single '1' bit.
<br>2 is 0 0 1 0, 4 is 0 1 0 0, 8 is 1 0 0 0 etc.
<br>Hence, we can test this logic using the below simple code.

       int i = 8;
       return ((i & (i-1)) == 0); 
       // The final result equals to zero for the number that is power of 2.

Let's verify this with another example, number 7 ==> 0 1 1 1
<br>Step1: (7-1) = 6 ==> 0 1 1 0
<br>Step2: 7 & 6 ==> 0 1 1 1
<br>$~~~~~~~~~~~~~~~~~~~~~~~~~~~$ & 0 1 1 0
<br>$~~~~~~~~~~~~~~~~~~~~~~~~$ ______________
<br>$~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~$ 0 1 1 0 ==> 6 //The final result is not zero.

### XOR of a given range

In this exercise, we would like to find the XOR of given range of numbers.
<br>Eg: XOR of 5 is 5^4^3^2^1
<br>Similarly XOR of 8 is 8^7^6^5^4^3^2^1
<br>So, in order solve this problem, if we go by brute force approach, we have to find the XOR of numbers one by one until the given range. 
<br>This will result in O(n) complexity. As the n denotes the range of numbers.
<br>The optimal solution is to find the pattern of results for each range.
<br>Eg: XOR of 2 is 2^1 = 0 0 1 0 ^ 0 0 0 1 => 0 0 1 1 = 3
<br> XOR of 3 is 3^2^1 = 0 0 1 1 ^ (2^1) = 0 0 1 1 ^ 0 0 1 1 = 0 0 0 0 //XOR between two same numbers results zero.
<br> XOR of 4 is 4^3^2^1 = 0 1 0 0 ^ 0 0 0 0 = 0 1 0 0 = 4
<br>If we keep doing this XOR for a several numbers, we can conclude the below formula, 
XOR of a range of numbers n is:

              (n%4 == 0) = n
              (n%4 == 1) = 1
              (n%4 == 2) = n+1
              (n%4 == 3) = 0

Using this formula, the XOR of numbers range till 8 is (8%4 == 0) = 8. 
<br> range till 6 is, (6%4=2)=6+1=7.
<br> range till 11 is, (11%4=3)=0. 
<br> range till 9 is, (9%4=1)=1. 
<br>This solution results in O(1);

Using this technique, we can also find the sub range of numbers.
<br>Eg: The XOR of numbers ranging from 4 till 8. Ie. 4^5^6^7^8.
<br>To solve this problem, We should find the XOR between numbers ranging between 1 to 3 and (1 to 8).
<br> (1^2^3) ^ (1^2^3^4^5^6^7^8) = (4^5^6^7^8) // The XOR between same numbers 1, 2 and 3 results zero.
<br>Hence, we can find the XOR for range (1 to 3) = (3%4 = 3) = 0.
<br>XOR for the range (1 to 8) = (8%4 = 0) = 8
<br>So, (1^2^3) ^ (1^2^3^4^5^6^7^8) = (0^8) = 8.

### XOR of XOR of sub set of arrays

Let's understand this problem with an example array [1,2,3]. The possible sub arrays are [], [1], [2], [3], [1,2], [1,3], [2,3], [1,2,3].
<br>The XOR of each of these sub sets are in the order, 0, 1, 2, 3, 3, 2, 1, 0.
<br>The XOR of each of these results: 0^1^2^3^3^2^1^0 = 0.
<br>The important thing to notice is that if the array contains more than one element, the XOR of XOR of sub arrays results to zero always.
<br>If the array contains a single element, the XOR of XOR of the sub array is that single element only. Eg: XOR of XOR of [1] is 1 ,[2] is 2 etc.