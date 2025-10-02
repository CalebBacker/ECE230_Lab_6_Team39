# Number Theory: Addition

In this lab you've learned the basics of number theory as it relates to addition.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Questions

### 1 - How might you add more than two bits together?
Connect more full adders together, chaining cout of the earlier adders into the cin of the later adders,
 while leaving cin as a constant 0 for the first adder making it a half adder.

### 2 - What is the importance of the XOR gate in an adder?
It's important because you cannot go over 1 in binary. Adding 1 and 1 should give 0 for the Y (sum), letting the carry out handle the
carry over 1.
### 3 - What is the largest number a two bit adder can handle? What happens when you go over?
A two bit adder takes in two, two bit, numbers the largest of which can be 3 (11) and outputs a 3 bit number the largest of which can be 6.
If it were to go over, which it cant, you would need another full adder to handle to carry out of the first adder.
