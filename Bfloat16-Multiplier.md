verilog/adder_comb/bfloat16_mult.v
------------

# bfloat16 Multiplier
## 1. Overview
Brain float (Bfloat) format is widely used in AI processors. We decide to use bfloat16 for our Verilog implementation because precision is not as important as the range in machine learning applications, and 7 mantissa bits are sufficient to represent the precision. This format saves both memory and logic spaces, while yields comparable results with other formats such as single-precision floating-point. Moreover, making the multiplier in RTL ensures that our source code library is compatible with any device. We limit the use of board-specific modules such as the built-in DSP components. The DE2 Intel 32-bit multiplier with DSP is used to benchmark against our implementation.

The function for the multiplier can be described as shown as:
```
module bfloat16_mult(clk, a, b, out);
```
where out, a, and b are all 16-bit bfloat numbers and clk controls the flow of the input and outputs.
## 2. Algorithm
<p align="center">
<img src = https://github.com/athlaing/CNN/blob/testbench/image/image6.png>
</p>
<p align="center">
Figure 1
</p>
As shown in Figure 1, the sign bit is x[15], the exponent bits are x[14:7], and the fraction (mantissa)  bits are x[6:0]. To multiply two floating point numbers, we can perform XOR on the sign bits, add the exponent bits and multiply the mantissa bits.

### 2.1 Sign bit
The sign is XOR of the input sign:
```
out[15] = a[15] ^ b[15];
```
### 2.2 Mantissa bits
x[6:0] 7 bits represent the mantissa. They can be treated as fixed-point numbers and with .xxxxxxx precision and we can use fixed-point multipliers. However, it is important that the implicit ‘1’ bit is added to the beginning of .xxxxxxx when the exponent is not a denormal exponent, resulting in 1.xxxxxxx. For fixed-point multiplication, we use Booth's multiplication algorithm. It is a crucial optimization from the naive multiplier implementation because it can greatly reduce the number of partial products produced. For example, multiplying two 9-bit numbers only generates 5 partial products while the naive algorithm generates 9 partial products.
#### 2.2.1 Booth’s Multiplication Algorithm
The multiplier is decoded three bits at a time and the encoding table is shown below.
<p align="center">
<img src = https://github.com/athlaing/CNN/blob/testbench/image/image2.png>
</p>
<p align="center">
Table 1
</p>
If the multiplier is 001011101, ‘0’ is always appended before encoding, thus resulting in 0010111010. The encoding is done from right to left in groups of three with a stride of 2. So the encoding groups are 010, 110, 011, 010, and 000. Therefore, the encodings are +x, -x, +2x, +x, and 0 respectively. When laying out the partial products, 2 LSBs (multiply with 4) are added each time we move from one partial product to another. Therefore, we have

```
+x  * 1
-x  * 4
+2x * 16
+x  * 64
0   * 256
```

where x is the multiplicand.

To add the partial products, we used specialized compressor adders because carry propagate adders have low latency and carry has to propagate from LSB to MSB to complete the calculation.


(see booth_encoding() module for source code)

#### 2.2.2 Compressor Adder Circuit

We implement 4:2 and 3:2 compressors in order to compress four rows of partial products to two and three rows of partial products to two without allowing the carry to propagate right to left. The circuit diagram of 4:2 adder is shown below.
<p align="center">
<img src = https://github.com/athlaing/CNN/blob/testbench/image/image3.png>
</p>
<p align="center">
Figure 2
</p>

The 3:2 adder is the Full Adder shown above. The adding operation and how the carry and sum bits are passed down are shown below.

<p align="center">
<img src = https://github.com/athlaing/CNN/blob/testbench/image/image1.png>
</p>
<p align="center">
Figure 3
</p>
For partial product pp0 to pp3, we use columns of 4:2 adders to compress them into two rows. For the resulting two rows and pp4, we use regular carry propagate adders to produce the result.


(see adder42() and adder32() for adder source code)

(see bfloat_man_mult for fixed-point multiplier source code)

#### 2.2.3 Mantissa multiplication with Quartus DSP component

The above section describes multiplication with Booth’s multiplication algorithm. Alternatively, we can use a*b to multiply the fixed point portion. In some FPGA implementations, such as Quartus, the synthesizer will map the ‘*’ operation to the FPGA’s dedicated DSP block. In our case, the 9-bit multiplication is mapped to the 9-bit DSP multiplier. As shown in Figure 4, the white column contains the dedicated DSP blocks while the blue grids contain the logic elements (LE).


<p align="center">
<img src = https://github.com/athlaing/CNN/blob/testbench/image/image4.png height="400">
</p>
<p align="center">
<img src = https://github.com/athlaing/CNN/blob/testbench/image/image5.png height="400">
</p>
<p align="center">
Figure 4: DE2 chip planner with (top) and without (bottom) DSP multiplier
</p>

#### 2.2.4 Format Adjustment
The 9-bit adder outputs 18 bits output but we know that only 16 of them are useful bits. Therefore, we took the bottom 16 bits and compacted it back into the 7-bit mantissa format. Therefore, we moved the decimal bit to 1.xxxxxxx and the shift amount is added to the exponent of the output.

(see bfloat_mult() for source code)


### 2.3 Exponent bits

For exponent bits, we subtract the bias 127 for the representation. To calculate the output, we add the exponents of a and b. Also, as mentioned in 2.2.3, we add or subtract the shift amount from our exponent output. For bias 127 is added back to the final output to convert back into the floating-point format.

(see bfloat_mult() for source code)
