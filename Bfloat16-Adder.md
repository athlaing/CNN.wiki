verilog/adder_comb/bfloat16_adder.v
---------

## 1. Overview
The function for adder can be described as shown:
module bfloat_adder(clk, a, b, out);
where out, a, and b are all 16-bit bfloat numbers and clk controls the flow of inputs and output.

## 2. Algorithm
<p align="center">
<img src = https://github.com/athlaing/CNN/blob/testbench/image/image6.png>
</p>
<p align="center">
Figure 1
</p>
As shown in Figure 1, the sign bit is x[15], the exponent bits are x[14:7], and the fraction (mantissa)  bits are x[6:0]. 
Figure 1

### 2.1 Check denormal

After the bias (127) is subtracted from the exponent, it is checked whether it is a denormal number or not. If it is a denormal number, an implicit ‘0’ will be concatenated to the left of the mantissa, resulting in 0.xxxxxxx. Otherwise, an implicit ‘1’ will be concatenated to the left of the mantissa, resulting in 1.xxxxxxx. 

### 2.2 Adjust exponent

The difference between the exponents of a and b is calculated to determine the larger exponent. Then, the smaller of the two exponents is adjusted to equal the larger exponent. To compensate for the adjusting of the smaller exponent, its mantissa needs to be shifted by the amount increased in the exponent by right shifting (>>). If the difference is zero, no changes are made to the existing exponents and mantissas. 

### 2.3 Determine arithmetic operation

If the signs of a and b are the same, mantissas of a and b are added. If the signs are different, the mantissa of smaller input is subtracted from the mantissa of larger input and the sign of the output will be the sign of the input with larger mantissa.

### 2.4 Multiplex output

The operations in 2.1 - 2.3 entail the entire addition/subtraction operation of bfloat. However, the edge/extreme cases needed to be handled differently without performing 2.1 - 2.3. If either a or b is inf or NaN, {16{1’b1}} is produced at the output. If a is zero and b is a non-zero, b is produced at the output and vice-versa. Therefore, the inf/NaN case, one of them is zero case, and normal operation case are multiplexed at the last stage of the adder.
