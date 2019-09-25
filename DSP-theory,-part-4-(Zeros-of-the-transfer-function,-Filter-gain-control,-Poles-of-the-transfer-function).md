# Zeros of transmission

Using coefficients a_0 = a_1 = 0.5 when using a feed-forward filter completely destroys the Nyquist frequency, making the output 0 at that specific frequency. In this case, the Nyquist frequency is a zero of that specific filter. We can see this by solving the transfer function for z:

![](https://imgur.com/wtW7P8M.png)

We see that the polynomial becomes zero when z = -1.0 + j0. This corresponds to a value of -1 on the real axis, which in this case is the Nyquist frequency. 

# Filter gain control

![](https://imgur.com/iohc2Y3.png)

# The poles of the transfer function

A feed-back filter produces poles of transmission, frequencies when the output goes to infinity. For a simple first order case, this can be done by inspection. 

![](https://imgur.com/clxStXb.png)