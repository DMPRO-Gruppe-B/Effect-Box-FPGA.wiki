It is a common idiom that sound consists of sine-waves. The issue is that a cosine-wave phase-shifted can also be sampled as a sine wave. This is not ideal because sine and cosine have different properties. As such, we need a function that behaves in a sinusoidal manner and encapsulates both sine a cosine. 

Such a function exists and is called the complex sinusoid:

![](https://imgur.com/GAijiVo.png)

Eulers equation is:

![](https://imgur.com/QH1lumo.png)

In the context of a DSP, the _j_ is known as the phase rotation operator, multiplying a function by _j_ rotates the phase 90 degrees.

For our purposes, we modify Eulers equation by replacing <img src="http://www.sciweavers.org/tex2img.php?eq=%20%5Ctheta%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt=" \theta " width="17" height="15" /> with <img src="http://www.sciweavers.org/tex2img.php?eq=%20%5Comega%20t&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt=" \omega t" width="26" height="14" />, where <img src="http://www.sciweavers.org/tex2img.php?eq=%20%5Comega%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt=" \omega " width="18" height="11" /> is the frequency in radians/second and _t_ is the time variable. The result is the following plot:

![](https://imgur.com/pPO0Kdj.png)

Usually when dealing with complex numbers, it is easier to plot in polar form. 

![](https://imgur.com/tUInZBs.png)

Acquiring the resulting radius and angle, given by a complex number on the form A + jB

![](https://imgur.com/m6vXG6v.png)

![](https://imgur.com/6F15b75.png)

The transfer function is the output divided by the input, explained further in the next section.

Acquiring the frequency response and phase response plots are done mathematically by manipulating the transfer function, like so:

![](https://imgur.com/mHij9qo.png)