---
excalidraw-plugin: parsed
tags:
  - excalidraw
---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
First Order Methods ^IDCj9kBt

Constant Step Size ^vCbx1N94

Too Large ^4pLgNFLW

Too Small ^9qByFQkh

Line Search ^RVVoMcgX

Armijo Backtracking Method ^3TH3xptX

Start with a large step ^T8G7Fo0T

is a small constant
usually  ^ZYqIZmmW

                 tells how the loss is expected to change if we move in that direction ^7afYmBf4

step size is rejected and reduced ^hEBoVfp0

if ^n3D6sdZl

commonly ^awAiamqN

actual decrease in the loss must be at least a fraction c of the decrease predicted by the local gradient. ^3KFVkL8Q

Define ^oW0NuXJm

The original high-dimensional optimization problem becomes a one-dimensional problem: ^2LsF6BBT

where    step size that gives the lowest loss along this direction ^KBZGYJVg

for a differentiable function: minimum occurs where the slope is zero ^1sDuxYyo

If the loss is convex, this subproblem is also convex, because ^ctVW0L6v

is a convex function of an affine function of   , for fixed      and  ^vWCO9FR3

For a quadratic loss  ^fwv38xg7

computing the derivative of    gives: ^ZDTdzF6f

Solving for               gives: ^70ShcNxS

where    is the descent direction. ^QwFordEx

backtracking continues until the loss decrease is sufficient. ^wHRnc8vX

gradient at the current step size  ^sPqvNvmA

This points in the direction of maximal increase in   , so the negative gradient is a descent direction. ^BZ4vs4jM

Any direction    is also a descent direction if the angle    between    and    is less than 90 degrees and satisfies ^zSKEf7SG

The best choice would be to pick:                known as the steepest descent. ^CorrnOSx

Convergence rates ^Yis5HaJC

Deriving the convergence rate for a quadrative objective   ^HYwNLo92

with ^3c8Lca0t

suppose we use steepest descent with exact line search ^cuUGVT3s

Convergence rate ^6zMqSPrZ

where ^gt2KSewK

is the largest eigenvalue of ^0ZtAGCbb

is the smalles eigenvalue ^KBGPkRkH

Rewrite: ^bWyyvnnH

where ^DcNMqF08

is the condition number of ^dFTwSCh2

(      is positive definite the quadratic has a unique minimum) ^8uAcqvzo

tells us how curved/steep the function is in its steepest direction ^riWawt4I

tells us how **curved/steep** it is in its flattest direction ^GPrc67Nq

if they are very different, the bowl is very elongated ^ovfTvEK4

if they're similar, the bowl is much more symmetric ^nHS8j4YU

Suppose ^So9MEHA0

then ^LJ0LBmbP

in this case, exact line search can reach the optimum in one step ^o3TrfBw2

For a very elongated bowl:  ^xV4hcZTb

so ^rEoDYODw

If     is close to    we're only reducing the error by a small amount each iteration. ^rQtrKgvK

Generally for non-quadratic functions, the objective will often be quadratic around a local optimum. ^E2yzJZki

Hence, the convergence rate depends on the condition number of the Hessian at that point ^K5H7BO2F

Approximate the loss function using the second-order Taylor expansion ^5yCoiGum

because at the local optimum, ^dSmaI0Lg

is the Hessian ^iGfULrFz

near the optimum, the Hessian plays the same role that      played in our quadratic example ^16ZlORkP

so we care about ^S0IuwrYw

near the optimum ^zPvDB8BB

We can often improve the convergence speed by optimizing a surrogate objective (or model) at each step which has a Hessian that is close to the Hessian of the objective function. ^Y5xyq7pc

(Instead of blindly following the raw gradient, construct a better local model of the loss a geometry that is easier to optimize to reduce the bad conditioning) ^t9NUdk8H

* this is the general motivation behind methods such as Newton's method, quasi-Newton methods, and preconditioning * ^Kxd5C5xX

Momentum Methods ^UuKxlT3z

Regular Gradient Descent: ^ORRQS8ma

the direction of the next step depends only on the current gradient. ^kGSviKv2

if the gradient suddenly changes direction, gradient descent immediately changes direction too. ^IXGUbxrZ

causes the zig-zag behavior ^wIbBPKU9

where ^rbJ1nyhS

is the momentum ^qYs3Mekk

controls how much previous motion is retained ^xF1ZnK6I

substitute ^nwtis8Gx

or ^W410stPa

decreases exponentially as we go further into the past ^498ZrsUU

for  ^XC8WPh6y

the weights are: ^aDG5Nxat

the most recent gradient has weight 1 ^tVWCpZsS

What is the limit if the gradients are the same? ^VlVJfKkB

factor out g: ^UMsYEuVM

for a finite geometric series: ^geBlf42K

so ^r8R2I2DT

since  ^WUhuvGbS

as ^I4v2zonp

therefore: ^Rv2Z0r96

for ^4gLjYAoJ

Nesterov momentum ^ku2FdRzW

Problem: standard momentum may not slow down enough at the bottom of a valley, causing oscillation ^L1Dsb14i

Standard momentum evaluates ^zAGSboPE

at the current position ^C2dxrRHj

Then calculates next momentum ^xx2IvKBt

using the previous momentum ^2wtvacKL

and current gradient ^2h9fNm7e

Next, makes the move:  ^0zcj2OoV

Nesterov: ^AGuA2pv5

look ahead before evaluating the gradient ^yLhs9apU

Predict where momentum will take you: ^2vM7brkQ

new gradient not incorporated yet ^mBsHAckm

evaluating the gradient there:  ^vpwPKceG

tells us what the slope looks like at the location we're about to reach ^dxjDC7Q7

calculate the new momentum using this gradient ^ZNehTzdt

instead of ^KmfZg7Hn

If the gradient at the look-ahead position points in a different direction from the current momentum,         and                 partially cancel and slow the movement ^QS4cPFkt

among methods that only use gradient information, Nesterov achieves the best possible convergence rate for this class of convex functions with Lipschitz-continuous gradients 
                                    
                            (in theory) ^wx4JO5R8

Nesterov accelerated gradient method is provably faster than steepest descent for convex functions when      and     are chosen appropriately.  ^QeulN2Nd

The proof assumes the gradient is Lipschitz continuous (the gradient does not change arbitrarily quickly) ^DycSV6bZ

There is some constant  ^CzIQwLts

gives us a bound on how quickly the slope of the objective can change ^HYEqU4bg

Reveal ^aarMTDei

Reveal ^HDaHHBIy

Reveal ^K17N1ibA

Reveal ^ABWyuzIj

Reveal ^frbUIX5B

Reveal ^3QEoKkf5

Reveal ^7XBRYqgo

Reveal ^EVeneg4o

Reveal ^tYJeGnxT

Reveal ^LXWyGfcX

Reveal ^97TgZ4aW

Reveal ^iNqQHUfH

Reveal ^aao2Zl6e

Reveal ^7Oi5W49N

Reveal ^qZDrJYuv

Reveal ^HgJzPUnG

Reveal ^aIKCj3UH

Reveal ^sfa12NbA

Reveal ^cstiY36R

Reveal ^D4fO5p0g

Reveal ^2j8R9Z3O

Reveal ^sK0RcIl1

Reveal ^76v1GA1Q

Reveal ^0z8ybhSK

Reveal ^kklnoupQ

Reveal ^ytX1YPBI

Reveal ^y0V1ZCF4

Reveal ^Hn34tZu4

Reveal ^matK4Zua

Reveal ^4Kre2NXF

Reveal ^wIASSYKZ

Reveal ^WbCjsVE5

Reveal ^sWAd8T9G

Reveal ^nE3GJmcM

Reveal ^DdfPuaAj

Reveal ^O7jX2B17

Reveal ^E2y4EN8A

Reveal ^kR5bGYzS

Reveal ^ZpZBDDL9

Reveal ^mjKI48WL

Reveal ^z0er3ZdA

Reveal ^CAwuekwd

Reveal ^CDRdc6dy

Reveal ^U9e8SXIm

Reveal ^TxyuOoP9

Reveal ^b10qM7wP

Reveal ^jac5V3eJ

Reveal ^J4e3a2LV

Reveal ^IszayuRF

Reveal ^Io9EGvOL

Reveal ^TOzB9K3Z

Reveal ^5JQHu3Ar

Reveal ^K9NC2no8

Reveal ^a2cJ0mjt

Reveal ^ydjcsn7H

Reveal ^pMVkDhO2

Reveal ^GsvOk6xQ

Reveal ^wmy6PLcP

Reveal ^MTSsxf4r

Reveal ^9vMs4PNI

Reveal ^QRmgAJfC

Reveal ^2ueNJhS3

## Embedded Files
bbabd4dac18ec9e560a1d7663b10b449fba5c7d5: $$\mathcal{L}(\theta)$$

b4a4bbf993ce7fe99146f8c6c48e024f16c0553c: $$\theta$$

1f925f9aeacc2fcad60f617faa8f6d9ea12b739a: $$\theta_t$$

623461ccdea5661cc97fd69e7085cb6ac9028356: $$\theta_{t+1}$$

bfc8e81f8a199e8557ac2cf867c4150d228116dc: $$\theta_{t+1} = \theta_t + \eta_t d_t$$

2989eea580f3b07cca5f184e03ace6040e82ad11: $$\mathcal{L}(\theta)$$

693c6c88cb60251e810b59ba77f1071cd9df8619: $$\theta$$

4b4302267910577e628cab28c23155303b219379: $$\mathcal{L}(\theta)$$

68bc0b12fd111b6726c371d50b7ba2f0921e266b: $$\theta$$

d5203d582751a457da5ddbec9f12df3565ea33ce: $$\eta$$

f37aae80d08e171a9d3db0e1c87090bdcdffa5b0: $$\eta$$

344ae3bc170edd45fabd3ab9a7b72ec764a8cd6b: $$\eta_t = \eta$$

eb693da1fde8640de2a4979950dce9fab2e9665a: $$\mathcal{L}(\theta)$$

3dd44edbe3fe69273f1118cc77537355a4ded7d0: $$\theta$$

48cdb92aeaec12278b08c12d4ff0f5ec48f092a7: $$\eta = 0.001$$

1b1f5a39d7c58bf725bb35f2e998853d00025b73: $$\eta = 0.002$$

26d7334f6dfca6e42900f4614fb10aa21996e0b8: $$\eta = 0.005$$

eb59cee8675cfc5e2c54018556846f4147cd5c94: $$\eta = 0.015$$

5e1e669243a2648c89e86294ca00615cff6a9ac2: $$\eta = 0.02$$

6f42f610d7c6cd530a0c5afd7dec374134327bb0: $$\theta_2$$

6f5d71384e89982bcb0b6fa2961cb3c31e147920: $$\theta_1$$

e411789f6eb8b80a130a7cbc51cc36fc22ef38a4: $$\eta = 0.001$$

7161d215193e5ada43b03e2118b4dcb2bc2800de: $$\eta = 0.002$$

60b80cd3d65db8e9f8183e819e4d84c72a826f24: $$\eta = 0.005$$

9da9172aba7a8974d34423267f226892af6b0bd8: $$\mathcal{L}(\theta)$$

000edbb1fab81303858236b942dc19df507f0fa2: $$\theta$$

6e0fb5c15c85575d76afd34f258480bd347f3372: $$\eta = 1$$

2dcd7d9f34a54e276ae131881e7e8c76300f177f: $$\mathcal{L}(\theta)$$

94be5a28d146793c553a95d708510f0fea69cd37: $$\theta$$

5004a8bc944ffaf893957dda8df0d9b9e41458b5: $$\eta = 0.05$$

35dbb72b0f074f806328806ae040ce93001178dd: $$\mathcal{L}(\theta_t + \eta d_t) \le \mathcal{L}(\theta_t) + c \eta d_t^\top  \nabla\mathcal{L}(\theta_t)$$

de9e291ef5b1e55b80bb8ba3d118571b0ca5cae0: $$c$$

d35bdabcaf311c15d4c39f7111d61411439e68cc: $$c = 10^{-4}$$

e033b035576d9582c6cbad992b0ef466b42d43f4: $$d_t^\top \nabla \mathcal{L}(\theta_t)$$

5b7db47e18f7cb0353a967be0973f5ac6dc066bd: $$\eta \leftarrow \beta \eta$$

fd1694d92ed2e19f66427a8847bdfd263c55c131: $$\mathcal{L}(\theta_t + \eta d_t) >\mathcal{L}(\theta_t) + c \eta d_t^\top  \nabla\mathcal{L}(\theta_t)$$

6e38b4936994e84ef1ef70e6c5f5c28b15f3cd47: $$0 < \beta < 1$$

fb319f0681d5b715fb8a94e6e9399a578c40583e: $$\beta = 0.5$$

a3920ea9f15a3122434c4d3fdef11fd4ce3d6d86: $$\phi_t (\eta) = \mathcal{L}(\theta_t + \eta d_t)$$

5c0b734f24abb25d056e4dd3817e38f87dac494f: $$\eta^\ast = \underset{\eta}{\operatorname{argmin}} \phi_t (\eta)$$

c49312d2f5b95aba9299d58d9d97d430ff29a313: $$\eta^\ast$$

eefbd919361b0e8bc20ca62fd2dc3d1b09e3906f: $$\frac{d \phi_t} {d \eta} = 0$$

4b53fbc2426cbcad7e6711876d4cd30b04edef1b: $$\phi_t (\eta) = \mathcal{L}(\theta + \eta d_t)$$

d499a80eadcaf0682e6872431fa269ebf35a04e2: $$\eta$$

38ef059df83853337638e79f56a1c5cb9f91dc8b: $$\theta_t$$

445ef60e1f4f44f840f33ac53b0acb94a8a72bce: $$d_t$$

467a6bc161bd18a356b75e8bc7e350366ff369b4: $$\mathcal{L}(\theta) = \frac{1}{2} \theta^\top \mathbf{A} \theta + b^\top \theta + c$$

5d91aa2582c2ae9e01457b88ba9c93fa5c491525: $$\phi$$

b0ef2cce367aadfc1edc443e795f0e336be74fd2: $$\begin{align*}
\frac{d \phi(\eta)}{d\eta} &= \frac{d}{d\eta} \left[ \frac{1}{2} (\theta + \eta \mathbf{d})^\top \mathbf{A} (\theta + \eta \mathbf{d}) + b^\top (\theta + \eta \mathbf{d}) + c \right]  \\
& = \mathbf{d}^\top \mathbf{A} (\theta + \eta \mathbf{d}) + \mathbf{d}^\top b \\
& = \mathbf{d}^\top (\mathbf{A}\theta + b) + \eta \mathbf{d}^\top \mathbf{A}\mathbf{d}
\end{align*}$$

7c603f175d45924e1111504f9f5e72742cca70fc: $$\frac{d \phi_t} {d \eta} = 0$$

d0330ba1fd5b3b0736a1bec1ae8cf8aa432d79e5: $$\eta = - \frac{\mathbf{d}^\top(\mathbf{A}\theta + b)}{\mathbf{d}^\top\mathbf{A}\mathbf{d}}$$

a52ffe2e92aa37b7cdc40aee6c59a077d439bb77: $$\mathbf{d}$$

da86591f096e0d501ac6ef8d32544a7180a1959e: $$\theta_t$$

cc6b9baaadaa4dbce7092eeb67555bfc220cf1e2: $$g_t \triangleq \nabla \left. \mathcal{L}(\theta) \right|_{\theta_t} = \nabla \mathcal{L} (\theta_t) = g(\theta_t)$$

58a98e95b0d3cc76025507519d3faca4bc0a03e7: $$f$$

f7f8ef2d79059f426edab101d9ba0bcd8899b644: $$d$$

a47cbd6acbf57bfffab9dfb855396e52c7364262: $$\theta$$

87efbb58d6ab8acf3ba46842fd8a345512396d17: $$d$$

b916b4074686083affb81cbc8e804893865222a8: $$- g_t$$

6267111a77610fd1fa351f76d66dda53432984d3: $$d^\top g_t = \lVert d \rVert \lVert g_t \rVert \cos(\theta) < 0$$

c87f0f9c8e74ad22363fd5cb40aa19b1b3ba2b2b: $$d_t = -g_t$$

38d387c711e41688e220925d9c5ef59cb93d5f7d: $$\mu = \left( \frac{
\lambda_{\text{max}} - \lambda_{\text{min}}
}{
\lambda_{\text{max}} + \lambda_{\text{min}}
} \right)^2$$

aae30127df3905adf5744b55ed06c62a714798b0: $$\mathcal{L}(\theta) = \frac{1}{2}\theta^\top \mathbf{A} \theta + b^\top \theta + c$$

6c168b9e820d566fa5c688aa7aec2ff527ace7cc: $$\mathbf{A} \succ 0$$

5116ccb8d315af91a0d8d6dc9e4c7e8c7be47d7e: $$\lambda_{\text{max}}$$

31285ae3ad74da136aa7ec98687d11916ebb66ae: $$\mathbf{A}$$

7516ca569d1cc6f817d04b358a03ff7f77a58b56: $$\lambda_{\text{min
}}$$

c8acafdaf4b0b7523c71e8da7e32bed75f2b0ec3: $$\mu = \left( \frac{\kappa - 1}{\kappa + 1} \right)^2$$

59a370b119e5f679abc1ae41c8b4ab5a796c7478: $$\kappa = \frac{\lambda_{\text{max}} }{\lambda_{\text{min}}}$$

e7f565b8366d1604bf4b11051af84cba206c2cad: $$\mathbf{A}$$

7f7eca26f5544dcaa316c073f13eaba448367c89: $$\mathbf{A}$$

9f05950cc24cd0ada8d7c2f2e22871a383fe52a2: $$\lambda_{\text{max}}$$

b15668b19e932c180225a736ec223f23016610fd: $$\lambda_{\text{min
}}$$

51f53cbb9d9827223a4fe5a9ff0ab186ad6a8ce8: $$\lambda_{\text{max}} = \lambda_{\text{min
}}$$

dfeb55d07ac046108f3bd5ac7777ba7fc2276167: $$\kappa = 1$$

e5f988f257dfe872110c3049e50c7a8b6658057d: $$\mu = \left( \frac{1 - 1}{1 + 1} \right)^2 = 0$$

4dbbaacc05ad82f69e2c7531963f342cae0cd100: $$\lvert \mathcal{L}(\theta_{t+1}) - \mathcal{L}(\theta_{\ast}) \rvert \le 0 \cdot \lvert \mathcal{L}(\theta_{t}) - \mathcal{L}(\theta_{\ast}) \rvert  = 0$$

ec8d9a1ad17ab144415705c7a06c5c2eb9f6bf8b: $$\lambda_{\text{max}} \gg \lambda_{\text{min}}$$

f34971d88724c15a5b06625dee37b7f73c16b094: $$\kappa \gg 1$$

c20919703fcbfe498d46fc0b3b5299e97dc8c549: $$\frac{\kappa - 1}{\kappa + 1} \approx 1$$

358239fb513ab5c1de1849730cbb60d3d9fdae01: $$\mu \approx 1$$

f006b4d87bcff2222032bca99225d30aeffd0ea6: $$\mu$$

d14412da33c187665870b95736c44d7cdf284ed7: $$1$$

1a5c9f58061f3259b49cc4e6917f76261388013b: $$\kappa(\mathbf{H})$$

a414b8500d9e191ae3a9d9a01069bbf7501b09bd: $$\mathcal{L}(\theta) \approx \mathcal{L}(\theta_\ast) + \frac{1}{2}(\theta - \theta_\ast)^\top \mathbf{H}(\theta_\ast) (\theta - \theta_\ast)$$

9e3af55e62347d99d865cf837663d70b50c2d415: $$\nabla \mathcal{L}(\theta_\ast) = 0$$

e8b0248d62439ff8ee69008f928440d92e1b1306: $$\mathbf{H}(\theta_\ast) = \nabla^2 \mathcal{L}(\theta_\ast)$$

971d87e6e612c62ace32e64cfabbad85b8b53083: $$\mathbf{A}$$

fdbbeeb1f3a8266c117a8068802b2b1aab8508ba: $$\kappa(\mathbf{H}) = \frac{\lambda_{\text{max}} (\mathbf{H})}{\lambda_{\text{min}} (\mathbf{H})}$$

a18d1267163a5ed3dff264baf18ac16c00d4b192: $$\begin{align*}
m_t & = \beta m_{t-1} + g_{t-1} \\
\theta_t & = \theta_{t-1} - \eta m_t
\end{align*}$$

e4a4454a1596031e173561453e7d12df32840801: $$\theta_{t+1} = \theta_{t} - \eta \nabla\mathcal{L}(\theta_t)$$

ce0c738792f63b0cbc1a41d203651152338214a0: $$0 \le \beta < 1$$

7571df5bd0ad9396d67068ebab0693b227605862: $$\beta m_{t-1}$$

b8e045e97e4eb864f16bd0a8aa2cdb19106a4962: $$m_t = \beta m_{t-1} + g_{t-1}$$

6398d8d14546da3b70cfecfd1ad9ccfa9367192b: $$m_{t-1} = \beta m_{t-2} + g_{t-2}$$

f107d212cecb3e0794e5557ed3e54fea790b38fd: $$m_t = \beta (\beta m_{t-2} + g_{t-2}) + g_{t-1}$$

af103d9a3d5211376ff069498b1d3a3a8497bb68: $$m_t = \beta^2m_{t-2} + \beta g_{t-2} + g_{t-1}$$

a064510e21e49069ae5d19f2d784a4b99f0ad23b: $$\begin{align*}
m_t & = \beta^2 (\beta m_{t-3} + g_{t-3}) + \beta g_{t-2} + g_{t-1} \\ 
&= \beta^3 m_{t-3} + \beta^2 g_{t-3} + \beta g_{t-2} + g_{t-1}
\end{align*}$$

7fc41f7ea9fed2745b08ceda9b00e40fecd46d4e: $$m_t = \sum_{\tau=0}^{t-1} \beta^{\tau} g_{t - \tau -1}$$

82f506f1d04232f30b25fb3667bd516c0c40e5e4: $$\beta^\tau g_{t-\tau-1}$$

e23f530c281a1b3bb6e80db4b358525449e06931: $$\beta = 0.9$$

5015a2754db6bc2e8c7bf6ae939205e56d09d953: $$1,0.9,0.81, 0.729, 0.6561, \dots$$

fbf6a2bf1ea4cea4610e71363a0cdee4582fbe14: $$g_t = g_{t-1} = g_{t-2} = \cdots = g$$

6d47134f6914f0b586f4f0f5a61bebd13220b825: $$m_t = g( 1 + \beta + \beta^2 + \cdots \beta^{t-1}) = g \sum_{\tau=0}^{t-1} \beta^{\tau}$$

6102fdd14758f2708036058dfb0381643aab6863: $$\sum_{\tau=0}^{t-1} \beta^\tau= \frac{1 - \beta^\tau} {1 - \beta}$$

b0142bd0cd18a199a025711e61f0a2e81c8b7bf2: $$m_t = g \frac{1 - \beta^\tau}{1 - \beta}$$

c9f800a49ddf46ecd0fd52db34d9b9a6e9bf5afb: $$0 \le \beta < 1$$

667f5de6a119a14436d6e3c0efa3b3a074bcfa93: $$\beta^t \rightarrow 0$$

4ace1dee460a382611f471050a83030675a8cc24: $$t \rightarrow \infty$$

dabf2f1eb53d16d3c50f775b87e554954fd655e4: $$\lim_{t \rightarrow \infty} m_t = \frac{g}{1-\beta}$$

adf48cefac96fe65afa2cf4dc2434f646a7b73f4: $$\theta_t \approx \theta_{t-1} - 10 \eta g$$

7befd2fc4c190a711b97ba3bf72be898c652e00e: $$\beta = 0.9$$

58429de7c26ff36554405af3ac31c7d739297faf: $$\color{#2f9e44}-\eta g$$

c85b51e7e19ce6c952aa216bf19a176d3d291678: $$\color{#e03131} -10\eta g$$

15291288f59bd16963f6175a25a5721619a62e30: $$\nabla \mathcal{L}(\theta_t)$$

4f3b275631dff242a4b1bde553e07907cd7aaf9d: $$m_{t+1} = \beta m_t + \nabla\mathcal{L}(\theta_t)$$

66432414b820841586581c239d225269a93b0cf9: $$m_t$$

e419a81a7733937a7cd7d941422448d5a8f5e3b7: $$\theta_{t+1} = \theta_t -  \eta \ m_{t+1}$$

5d68a02e8b6cb6594cbb9b5dac4372670ba630ad: $$\tilde{\theta}_{t+1} = \theta_t  - \eta \beta m_{t}$$

720f9af9549edb49126f568ab2d2b0c7a27b330a: $$\nabla \mathcal{L}(\tilde{\theta}_{t+1})$$

acbd9b6f5bc6173c080fca5d358b6082dbc47834: $$m_{t+1} = \beta m_t + \nabla \mathcal{L}(\tilde{\theta}_{t+1})$$

a3a1be8db415657fe58e7dc42c13556c0341ac3f: $$m_{t+1} = \beta m_t + \nabla\mathcal{L}(\theta_t)$$

2b6f555723f0d7aa7e608e4f9e34575093e0c273: $$\beta m_t$$

2ee3b0f5009905b1d87ba99a5b0de04293bec80f: $$\nabla \mathcal{L} (\tilde{\theta}_{t+1})$$

d4be9bb761224df3c0222ec294e130a090319517: $$\beta$$

5211f4db0c310011750e9c784be5d08c25f4e2b4: $$\eta$$

3ed97fe57b56c63f9ea440a870a70738eaf55362: $$\lVert \nabla\mathcal{L}(\theta_1)-\nabla\mathcal{L}(\theta_2)\rVert
\leq
L\lVert\theta_1-\theta_2\rVert$$

de82421e860c64f309bd541f9c16c8413d8de687: $$L$$

%%
## Drawing
```compressed-json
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=
```
%%