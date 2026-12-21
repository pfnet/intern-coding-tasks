# LT43 Quantization of Large Language Models on MN-Core L1000

## Coding Task
For this theme, solve only Task 1 below. Task 2 is optional for this theme.
- Task 1: (Undisclosed problem)

You can provide your solution in any language.

## Thematic Task
### Question 1

Consider a floating-point format with a 4-bit exponent, a 5-bit fraction (mantissa), and a bias of 7.
Compute the result of the subtraction
(`𝐴 − 𝐵`) for the following two numbers, and show the intermediate steps as well.

* A= `0∣1001∣01000`
* B= `0∣0111∣10000`

Show at least the following:

- the mantissas including the hidden bit
- the mantissas after exponent alignment
- the exponent and mantissa after normalization

### Question 2

(1) Describe the computation of a single transformer block in Llama 3 70B using mathematical expressions. Clearly specify the shapes of matrices and other tensors.  
(2) Consider applying post-training quantization to the parameters that appear in (1). Discuss what kind of quantization should be used for each parameter.
