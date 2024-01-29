Sunday, January 28th, 2024. Working on the assignment: "Data Types and Representation."

**Binary to Decimal**

To print numbers from binary to decimal, you have to first note how many digits are in the binary number. Start with the first digit going from right to left. The first digit in the one’s place is 0. The tens place is 1, now double the number every move to the left (1, 2, 4, 8, 16…). Now, take all of the digits with a 1 and combine them, ignoring the 0s. The sum of all the 1s will be your decimal number.

**Hexadecimal to Decimal**

Converting hexadecimal to decimal is a bit harder, as it requires you to multiply any number past the one's position by 16, then multiply each number by itself for the next digit. Also, hexadecimal uses letters, a through f, which represent 10 through 15 respectively. To determine the decimal number, you first take the first digit and find out what number it represents (if it is not already a number). Then move to the next digit, and multiply it by its positional number (for example if the number is in the tens position, multiply it by 16, and if it is in the hundreds position, 256 and so forth). After multiplying all of the numbers, add them together. The sum of each digit will be your decimal number. 

**Float Toy**

The float toy was, in all honesty, absolutely confusing to me. I played with it for around 15 minutes or so, but I couldn’t seem to find any pattern or correlation between what I was doing and what I was getting.