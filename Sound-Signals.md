The input signal is a 16 bit signed integer number representing the sound signal around an equilibrium at 0.
We will use 32 bits signed integer to represent this number by scaling it up.

Let
```
maxA = maximum positive amplitude of analogue input/output
maxD = maximum positive amplitude of digital signal.
```

The most essential operations will be done as follows:

## At ADC:
1) Represent input number by 32 bit SInt. (Pad with 16 zeros at left side)
2) Divide 1.) by maxA.
3) Multiply 2.) with maxD.

## Inside FPGA:
### Multiplication of signal with decimal number between 0 and 1:
1) Find desired precision, ex hundredth, and express the number 0.xx as (xx/100).
2) Divide data by 100.
3) Multiply 2.) by xx.

### Multiplication between two signals:
TODO!! (should this be done, and what is the desired effect?)
Suggestion:
1) Devide data1 by maxA.
2) Devide data2 by maxA.
3) Multiply 1.) and 2.)
4) Multiply 3.) by maxA.

### Addition of two signals:
1) Make sure you have two decimal numbers, n1 and n2, between 0 and 1, such that n1 +n2 = 1. (This is the mix attribute and 1-mix.)
2) Do "Multiplication of signal with decimal number between 0 and 1" for n1 and data1.
3) Do "Multiplication of signal with decimal number between 0 and 1" for n2 and data2.
4) Add 2.) and 3.) together

### Subtraction of two signals:
Same as addition, but with negative sign at the addition.

### Division of two signals:
TODO!! (should this be done, and what is the desired effect?)
Suggestion:
1) Straight forward division between data1 and data2.


## At DAC:
1) Devide processed signal by maxD.
2) Multiply 1.) with maxA. This should now be a 32bit SInt with 16 zero bits at the left side.
3) Take the 16 rightmost bits and send them to the DAC.