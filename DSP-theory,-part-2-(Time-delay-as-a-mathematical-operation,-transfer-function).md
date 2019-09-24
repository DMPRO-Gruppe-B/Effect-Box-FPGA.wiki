If we want to delay the simple sinusoid:

![](https://imgur.com/Xnhxmx1.png)

Since positive time goes in the positive x-direction, a delay of _n_ seconds is a shifting of -_n_ seconds. Thus:

![](https://imgur.com/WOzEkVVl.png)

This can be re-written as:

![](https://imgur.com/9oDM6Rp.png)

With this information in mind, we can write a first-order feed-forward filter. This filter delays a single sample, and then adds it to the current sample.

A generalized form of this filter can be written as:

![](https://imgur.com/RQ42aOQ.png)

Inserting our definition for the sinusoid into the schematic, we get:

![](https://imgur.com/hQUz9Qq.png)

The transfer function is defined as the output divided by input, and thus:

![](https://imgur.com/gxoy8Vd.png)

What's special about the transfer function is that it is not dependent on time, only the frequency omega. We can re-write the above equation as:

![The transfer function H](https://imgur.com/7keIypU.png)

Mathematically, omega is defined as:

![](https://imgur.com/te7H4Ou.png)

Usually, however, we think about frequencies in terms of Nyquist because it is helpful when analyzing filters. This is called the normalized frequency. To normalize the frequency, we let f = 1 Hz, and let omega vary from 0 to 2*pi across a 2*pi range. However, note that this also includes negative frequencies. 0 to pi maps to positive frequencies, while pi to 0 will create a mirror image of the frequency response, only with negative frequencies.

Example: Using the transfer function to evaluate a frequency at 1/2 Nyquist:

![](https://imgur.com/dH7Lp4i.png)

Graphically, it looks like this:

![](https://imgur.com/tA8q3Hq.png)

Now, we have evaluated the transfer function, but what would the plot look like if you evaluated a single ![](https://imgur.com/Xnhxmx1.png) term?





![](https://imgur.com/Uovlp3x.png)