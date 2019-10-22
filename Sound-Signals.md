The input signal is a 16 bit signed integer number representing the sound signal around an equilibrium at 0.
We will use 32 bits signed integer to represent this number by scaling it up.

Let
```
maxA = maximum positive amplitude of analogue input/output
maxD = maximum positive amplitude of digital signal.
```

The most essential operations will be done as follows:

## At ADC:
1) Represent input number by 32 bit SInt. (Pad with 16 zeros at right side)

## Inside FPGA:
### Multiplication of signal with decimal number between 0 and 1:
1) Find desired precision, ex hundredth, and express the number 0.xx as (xx/100).
2) Divide data by 100.
3) Multiply 2.) by xx.

### Multiplication between two signals:
TODO!! (should this be done, and what is the desired effect?)
Suggestion:
1) Divide data1 by maxA.
2) Multiply 1.) and data2.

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
1) Take the 16 leftmost bits and send them to the DAC.

## Modules:
### Multiplier
Multiplies a sample by a factor between 0 and 1. Takes a numerator and a denominator, in addition to the sample, as inputs. The numerator and denominator represent the factor. The sample is first multiplied by the umerator, and then the result is divided by the denominator. During this calculation we should use extra guard bits to temporarily protect against potential overflow on multiplication.

This module can be used when multiplying with coefficients in a filter, when mixing between two signals (dry/wet), or when scaling a signal with an LFO in a tremolo effect.

### Mixer
Takes two signals and an 8 bit number that represents the dry/wet mix ratio as inputs, and outputs the mixed signal. The mix ratio might be interpreted as 0 = dry, 255 = wet. The module should calculate the numerator and denominator from the mix ratio, and use a Multiplier on each signal before adding them.