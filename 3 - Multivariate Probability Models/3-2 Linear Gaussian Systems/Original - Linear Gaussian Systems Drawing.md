---
excalidraw-plugin: parsed
tags:
  - excalidraw
---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
Linear Gaussian Systems ^ZEHHehX9

Problem:
 ^gFmPh4Pu

Imagine there is some quantity we care about, but we cannot observe it directly. ^y3Ousw4M

Instead, we observe a noisy measurement: ^2uUSWlum

Suppose a house has two hidden characteristics: ^sTyA83Nb

Example: ^qT5mSaNQ

we observe two noisy measurements: ^kqJX45Xj

Suppose ^aRGfOKya

then ^09mXaXB3

for market value, location matters twice as much as size quality... ^hSpXiHNt

again location matters more... ^lcHwQ1np

For  ^V9PyUcFc

Both outputs depend on multiple hidden factors. ^lM0w8CZS

Suppose the market value estimate is not perfect. ^Yhr16qan

market value = 400
rental income = 90 ^zARPvXnE

add a noise term: ^oYlLnVXJ

ignore b for now, b = 0:  ^n6zfctC5

Suppose we actually observe ^7bkpQv8E

because of noise ^PQab2lnb

The generative process or the forward direction is:
    
    hidden factors . W -> expected measurement -> add noise -> observed y
    
    (given z, generating y) ^JvYba2nL

In practice, we observe y and try to infer z  ^vdbNA2zX

we can't just invert W to get:  ^TTQ4H4qH

since we are adding noise, there isn't exactly one 
there are many plausible values of  ^Tqc1mUMQ

we instead want ^ENXotXgI

We will use bayes rule  ^KyvJDy4y

Our prior belief:
    most houses are average
    extremely bad and extremely good houses are rare: ^gLCGrMmM

After observing y, we will update our belief about z: ^lIv1S1HM

Let's compare two possible hidden states: ^M3rioU1u

close to the observation ^VwdOL5ZZ

far from the observation ^4xOnwjJs

is large ^eyAiEXpr

is small ^HS3tCJmo

Bayes combines:
    house qualities that are generally plausible
    house qualities that explain the observation ^3hRP8VKP

Using Bayes Rules: ^hkzHpTc1

Using MVN Conditioning: ^ug0lPewu

form a joint distribution ^tdJ5mcDB

condition the joint: ^1GNk3pp9

i.e. ^euAuyWgM

after observing ^AzyCzCEM

Example: ^I4B4GsHi

the joint distribution: ^u8hbTia5

if we observe  ^WnrFdqCZ

we shift z by  ^S8u6a5To

(y is higher than usual, and due to their positive covariance,
z should also tend to be higher than usual) ^10RgL7sj

to update the original uncertainity: ^t1nn0JxN

reduce uncertainty by: ^WyFLOpyl

Posterior: ^wdnz5uxO

using the linear matrix ^q2vjRQmU

Substitute: ^FRaOofy2

Thus: ^ECG4EggE

We will use the posterior precision instead ^AEV5NRAq

then invert it to get the posterior covariance  ^AVTmoZOe

For a fixed z: ^8jhrk7vH

is fixed ^eKqDGfVl

likelihood ^PcEReQPp

from the prior we get: ^uuj6xW47

from the likelihood: ^lCEgcT81

for the posterior: ^DkZEjcZi

the joint distribution: ^3auOfmEq

posterior and joint distribution: ^gFfVzixR

collect the linear terms: ^CaArmZhl

so ^VhT6IytC

transpose  ^zpLzDduN

remove -2 from both sides ^cUBd7osP

factor out  ^3uLoYGIF

multiply by  ^y3IKVNXK

collect the quadratic terms: ^Ixm3kYcB

Deriving the above ^aS001S8y

Reveal ^ai3Qx804

Reveal ^4ahUGjBO

Reveal ^MXGpZ9xi

Reveal ^OF22zNQG

Reveal ^AJANDg15

Reveal ^Hk50NTqg

Reveal ^TBH5UeD5

Reveal ^BFwH5WTj

Reveal ^bETJrps5

Reveal ^lVEFfLVf

Reveal ^12fCaunD

Reveal ^PC5EGkvW

Reveal ^s6szOtye

Reveal ^OZ1eEcWh

Reveal ^ppnW1kfC

Reveal ^wKO0B7x5

Reveal ^BKCfGlQV

Reveal ^ZFkJG01b

Reveal ^VBTKKi39

Reveal ^io3DvmOl

Reveal ^2nZ3goAD

Reveal ^bGtUcCRR

Reveal ^fpuaH8O6

Reveal ^d03VL748

Reveal ^Enbzwa1W

Reveal ^DSZ4la20

Reveal ^vzYTEzZa

Reveal ^DHbFT8br

Reveal ^v5oSL14r

Reveal ^hxUIuF3Y

Reveal ^nOWx6HOr

Reveal ^n9X0Ikra

Reveal ^6TWc2lOo

Reveal ^bDLRvIb8

Reveal ^kcG5xMad

Reveal ^grlig2VW

Reveal ^zHlm2hox

Reveal ^zZkCe7kC

Reveal ^Sw67woT6

Reveal ^qWGdAqKA

Reveal ^t4KA0ETU

Reveal ^sJmTOD8S

## Embedded Files
13746e7093ca2e5c346388dcaf06af11717f8a7a: $$z$$

b5aa17557431917c707507539d32ab0653d70182: $$y$$

1e3c67041b1e4f454c01feff010ae58e9f904cd7: $$z = \begin{bmatrix}
\text{size quality}\\
\text{location quality}
\end{bmatrix}$$

3a6a258831d40f3142b38fc6f3760c4f43b7896f: $$y=
\begin{bmatrix}
\text{estimated market value}\\
\text{estimated rental income}
\end{bmatrix}$$

cc3c15377730a2cc0e854074dccf5781bcfe9769: $$W=
\begin{bmatrix}
100 & 200\\
20 & 50
\end{bmatrix}$$

d6f7fc2ac32f974b2d0a802ac963d40b941e2638: $$y = Wz$$

ff8eebcac5286ad5765ffcb9bcc89106e532c8cf: $$\begin{bmatrix} \text{market value}\\ \text{rental income} \end{bmatrix}
=
\begin{bmatrix}
100 & 200\\
20 & 50
\end{bmatrix}
\begin{bmatrix}
\text{size quality}\\
\text{location quality}
\end{bmatrix}$$

ecc46b5603d75d8124744b938f1aae5c78fdfac0: $$\text{market value} = 100\cdot \text{size quality} + 200 \cdot \text{location quality}$$

d479ea916a90747ae80aeca8c81b01e50fe27877: $$\text{rental income} = 20\cdot \text{size quality} + 50 \cdot \text{location quality}$$

0bad813c1521840089ff7e4ac3708752b3038894: $$z = \begin{bmatrix}2 \\ 1 \end{bmatrix}$$

3b52cb471684987f1df1dd1cdb52afb52d06baf0: $$Wz=

\begin{bmatrix} 100 & 200\\ 20 & 50 \end{bmatrix} \begin{bmatrix} 2\\ 1 \end{bmatrix}
=
\begin{bmatrix}
400\\
90
\end{bmatrix}$$

e1e7b4d2f7015d6551cac1dba408cf4a28b2f4a7: $$\epsilon \sim \mathcal{N}(0, \Sigma_{\epsilon})$$

d8af6f596cd454fd28072eb82d80f495f749dd21: $$y = Wz + b + \epsilon$$

43ba449debe865ff0e7fde4d0401accd52970914: $$y = \begin{bmatrix} 400 \\ 90 \end{bmatrix} + \epsilon$$

a6ea3b666519cb0f2c04f8a14cce3d86f32c8919: $$y = \begin{bmatrix}
420 \\ 95
\end{bmatrix} \ne \begin{bmatrix} 400\\90 \end{bmatrix}$$

16feb1c9b33f5f524bb1092d5044c2614f883dce: $$z = W^{-1}y$$

f8cab2d9054c0be7d26e513a238c69265cc1f874: $$z$$

95e06c819e54f221b86d34d5a750d048d1a778f8: $$z$$

f6dea62e98a226e72369c46300ce861909bd2791: $$p(z \mid y)$$

e4a829ba14db2b9d2f84792aa03ec7640d525661: $$z \sim \mathcal{N}(\begin{bmatrix} 0 \\ 0 \end{bmatrix}, I)$$

18e81e9675cef9b6e6aa71d6306458850fbbd817: $$p(z) \longrightarrow p(z \mid y)$$

b433fc7a3aa43b5e2e5765e6b9ab391aacb0932f: $$z_A = \begin{bmatrix} 2 \\ 1 \end{bmatrix}$$

95269f22d3c9f28aaaa4281517b12cc2195bfd98: $$W z_A = \begin{bmatrix}400 \\ 90  \end{bmatrix}$$

60ee6ad4a8ddabc160b439cd1d5f72d8b1eab096: $$z_B = \begin{bmatrix} -1 \\ -2 \end{bmatrix}$$

270ddac22b1bc5b2d92ac64c85e98983327cb339: $$W z_B = \begin{bmatrix} -500 \\ -120  \end{bmatrix}$$

1d2d17af459431a4735b95bec383882fa3625fc2: $$p(y\mid z_A)$$

5a6e5b98d2e923775b7ce4e82e86b0f117fba26e: $$p(y\mid z_B)$$

8c9bda5774ae4aa11dde189c3f5d7a098451851b: $$p(z \mid y ) \propto p(y \mid z) p(z)$$

b0db7c41c3bde4ab20a3aec2a88913fc7155f3c2: $$p(z \mid y) = \frac{
p(y \mid z) p(z)
}{
p(y)
}$$

7274a99386dc73ddcee836f91a30cfbac4b9855e: $$\begin{bmatrix}
z\\
y
\end{bmatrix}
\sim
\mathcal N
\left(
\begin{bmatrix}
\mu_z\\
W\mu_z+b
\end{bmatrix},
\begin{bmatrix}
\Sigma_z & \Sigma_zW^\top\\
W\Sigma_z & W\Sigma_zW^\top+\Sigma_\epsilon
\end{bmatrix}
\right)$$

6697fc83fbe3608eac9ca11140333836e3dd0813: $$p(z \mid y) =
\mathcal{N}
\left(
z\mid\mu_{z\mid y},
\Sigma_{z\mid y}
\right)$$

3152ddee18de6401fc1660bbab805f5d7491b5e0: $$\begin{bmatrix}
z\\
y
\end{bmatrix}
\sim
\mathcal N
\left(
\begin{bmatrix}
\mu_z\\
\mu_y
\end{bmatrix},
\begin{bmatrix}
\sigma_z^2 & \sigma_{zy}\\
\sigma_{zy} & \sigma_y^2
\end{bmatrix}
\right)$$

6999681428b85113c2dc9259a0592e0e529a0e89: $$y = y_0$$

fc93383716faa86ab48ef8ce8dd568b4f5574ea4: $$z\mid y=y_0
\sim
\mathcal N
\left(
\mu_{z\mid y},
\sigma^2_{z\mid y}
\right)$$

e856aa103e4806f5aa59c9aeb7568adf6caca7bc: $$\mu_{z \mid y}
=
\mu_z +
\frac{\sigma_{zy}}{\sigma_y^2}
(y_0-\mu_y)$$

cddb47558ef2b3d7c46318c40ccb94160444a42b: $$\sigma^2_{z\mid y}
=
\sigma_z^2-
\frac{\sigma_{zy}^2}{\sigma_y^2}$$

202646936fa71f47ac4e84fd9a10cd5ff19be85e: $$\mu_z = 10$$

dd74f154dd2ca5d34baf9085adc6055a497b322f: $$\mu_y = 20$$

726d23bb12c5f9a8f06a44262f52d851f0a78277: $$\sigma_z^2=4,\qquad
\sigma_y^2=9,\qquad
\sigma_{zy}=3$$

eb019ac07dc244fba2af9da12b687949b30ad308: $$\begin{bmatrix}
z\\
y
\end{bmatrix}
\sim
\mathcal N
\left(
\begin{bmatrix}
10\\
20
\end{bmatrix},
\begin{bmatrix}
4&3\\
3&9
\end{bmatrix}
\right)$$

27b023e58bca7a33508f6ff9d7f6924f6c80fb27: $$y = 23$$

1f23515c2d2e13147dd58a62f4adeaa7ed095385: $$\frac{\sigma_{zy}}{\sigma_y^2}
(y_0-\mu_y) = \frac{3}{9}
(23-20) = 1$$

c1e5ca666c109d5c04a6bfd1a86c2fa81e9fc2ee: $$\mu_{z \mid y}
=
\mu_z +
\frac{\sigma_{zy}}{\sigma_y^2}
(y_0-\mu_y) = 10 + 1 = 11$$

3254cd5e04b0dd6a5a3114b392f773b2414a15d4: $$\sigma_z^2=4$$

1d0b4602cdafe4712e861fe2980ae7a5116e0d06: $$\frac{\sigma_{zy}^2}{\sigma_y^2} = \frac{3^2}{9} = 1$$

cbf181d3c12b5b18844d07fa9cb1b337e4b89934: $$\sigma^2_{z\mid y}
=
\sigma_z^2-
\frac{\sigma_{zy}^2}{\sigma_y^2} = 4 - 1 = 3$$

0bae2bd6086758e7a8eefff1074baf2c4d9e7893: $$\begin{align*}
p(z \mid y) & = \mathcal{N}(z \mid \mu_{z\mid y} , \Sigma_{z \mid y}) \\[6pt]
\Sigma_{z\mid y} & =  \Sigma_{zz} - \Sigma_{zy}\Sigma_{yy}^{-1}\Sigma_{yz} = \Lambda_{zz}^{-1} \\[6pt]  
\mu_{z\mid y} &= \mu_z + \Sigma_{zy} \Sigma_{yy}^{-1} (y - \mu_y) \\[6pt]
& = \Sigma_{z\mid y} (\Lambda_{zz}\mu_z - \Lambda_{zy}(y - \mu_y))
\end{align*}$$

f8073eea64507dfe5001cb7317d1df89896d2f28: $$\begin{align*}
p(z \mid y) & = \mathcal{N}(z \mid \mu_{z\mid y} , \Sigma_{z \mid y}) \\[6pt]
\Sigma_{z\mid y}^{-1} & =  \Sigma_{z}^{-1} + \mathbf{W}^\top \Sigma_{\epsilon}^{-1} \mathbf{W} \\[6pt]
\mu_{z \mid y} & = \Sigma_{z\mid y} \left[ \mathbf{W}^\top \Sigma_{\epsilon}^{-1} (y - b) + \Sigma_{z}^{-1} \mu_{z} \right]
\end{align*}$$

fa7399779b786b19acaecf352cb050f4f86da6b6: $$W$$

a2a5d382fbccf4d88ff2a288179f2f71c008108e: $$\begin{align*}
\Sigma_{zz} & = \Sigma_z\\
\Sigma_{zy} & = \Sigma_z W \\
\Sigma_{yy} & = W \Sigma_z W^\top + \Sigma_\epsilon
\end{align*}$$

90ba9a92ed0bfca1125ebadc284d39e6afbdfaa4: $$\Sigma_{z\mid y} = \Sigma_z - \Sigma_z W^\top (W \Sigma_z W^\top + \Sigma_\epsilon)^{-1} W \Sigma_z$$

e8b910eea27a348338e86ab998d802334c23ea33: $$\Sigma_{z\mid y} =  (\Sigma_{z}^{-1} - \mathbf{W}^\top \Sigma_{y}^{-1} \mathbf{W})^{-1}$$

d0afecf8e53662978b82e091f53dee740f321798: $$\begin{align*} & z \sim \mathcal{N}(\mu_z, \Sigma_z) \\
& \text{Cov}(z, z) = \Sigma_z
\end{align*}$$

b80d48b9f28d8c7e8c67a38cac198ecb1df49e4a: $$\begin{align*}
\text{Cov}(y, y) &= \text{Cov}(Wz + b + \epsilon, Wz + b + \epsilon) \\
& = \text{Cov}(Wz, Wz)  + \text{Cov}(Wz, b) + \text{Cov}(Wz, \epsilon) \\
& \quad + \text{Cov}(b, Wz)  + \text{Cov}(b, b) + \text{Cov}(b, \epsilon) \\
& \quad + \text{Cov}(\epsilon, Wz)  + \text{Cov}(\epsilon, b) + \text{Cov}(\epsilon, \epsilon) \\
& = \text{Cov}(Wz, Wz ) + \text{Cov}(\epsilon, \epsilon) \\
& = W\text{Cov}(z, z)W^\top + \Sigma_\epsilon
\end{align*}$$

38b826b5edf6ca59d0c2438aee52d48bc5079cb5: $$\begin{align*}
\text{Cov}(z, y) & =  \text{Cov}(z, Wz + b + \epsilon)\\
& = \text{Cov}(z, Wz) + \text{Cov}(z, b) + \text{Cov}(z, \epsilon) \\
& = \text{Cov}(z, Wz) + 0 + 0 \\
& = \text{Cov}(z, z) W^\top = \Sigma_z W^\top
\end{align*}$$

aabb15d77267f3adde063ce54b5333a64437c483: $$Wz + b$$

1366e736585393ed48150b10371e22eefe946b9c: $$\begin{align*}
\text{Cov}(y \mid z) & = \text{Cov}(W z + b + \epsilon \mid z) \\
& = \text{Cov}(Wz + b \mid z) + \text{Cov}(\epsilon \mid z) \\
& = 0 + \text{Cov}(\epsilon) = \Sigma_\epsilon \\
p(y \mid z) & = \mathcal{N}(y \mid Wz + b , \Sigma_\epsilon)
\end{align*}$$

f4f012db6162829d28f01f287ae421573104eca4: $$\begin{align*}
p(z) &= \mathcal{N} (z \mid \mu_z, \Sigma_z)\\
& = \frac{1}{(2\pi)^{L/2}{(\lvert \Sigma_z \rvert})^{1/2}} \exp\left[-\frac{1}{2}(z-\mu_z)^\top \Sigma_z^{-1}(z - \mu_z)\right]
\end{align*}$$

805dad7d0496494de6d0ca2545bfe88652787c31: $$p(y \mid z) = \mathcal{N}(y \mid Wz + b, \Sigma_\epsilon)$$

b85327e317f88e60455d18b7b6ea41f68e97d738: $$p(z, y ) = p(y \mid z) p(z)$$

2acda7b0be6bff710f01479cda05e4425aa301dd: $$p(z \mid y )  = \mathcal{N}(z \mid \mu_{z\mid y}, \Sigma_{z\mid y})$$

7282d006dec796ba17adb71ab77129d1889e48ef: $$\begin{align*}
\ln p(z\mid y) &= -\frac{1}{2}(z - \mu_{z\mid y})^\top \Sigma_{z \mid y}^{-1}(z-\mu_{z\mid y}) + \text{const} \\[6pt]
&= - \frac{1}{2} \left[ \underbrace{z^\top\Sigma_{z\mid y}^{-1}z}_\text{quadratic} - \underbrace{2 z^\top \Sigma_{z\mid y}^{-1} \mu_{z\mid y}}_\text{linear} \right] + \text{const}
\end{align*}$$

66e758202d192b504f20062ff4e331974f5b420a: $$z^\top\Sigma_{z\mid y}^{-1}z = z^\top[ \Sigma_z^{-1}  + W^\top\Sigma_\epsilon^{-1}W]z$$

e522ae8f5c0f9c82d97a457a260683f2e94b78e4: $$\Sigma_{z\mid y}^{-1} = \Sigma_z^{-1}  + W^\top\Sigma_\epsilon^{-1}W$$

029ffa82374c0602fc094271263494fb07ea7f82: $$-2 z^\top \Sigma_{z\mid y}^{-1} \mu_{z\mid y} = - 2 \mu_z^\top \Sigma_z^{-1}z - 2z^\top W^\top \Sigma_\epsilon^{-1}(y-b)$$

6e0b81725ba4392aaeae2fa9229096ab8433cda6: $$z^\top \Sigma_{z\mid y}^{-1} \mu_{z\mid y} =  \mu_z^\top \Sigma_z^{-1}z + z^\top W^\top \Sigma_\epsilon^{-1}(y-b)$$

9420e8e35b6e28feaff2de87b9396cb38b93c84f: $$\mu_z^\top \Sigma_z^{-1}z = (\mu_z^\top \Sigma_z^{-1}z)^\top = z^\top (\Sigma_z^{-1})^\top \mu_z=z^\top \Sigma_z^{-1} \mu_z$$

71a448f3d79e669752c1a4b56718981e689ad3ae: $$\begin{align*}
z^\top \Sigma_{z\mid y}^{-1} \mu_{z\mid y} & =  \mu_z^\top \Sigma_z^{-1}z + z^\top W^\top \Sigma_\epsilon^{-1}(y-b)\\[6pt]
& = z^\top \Sigma_z^{-1} \mu_z + z^\top W^\top \Sigma_\epsilon^{-1}(y-b)\\[6pt]
& = z^\top \left( \Sigma_z^{-1} \mu_z + W^\top \Sigma_\epsilon^{-1}(y-b)\right)
\end{align*}$$

afeba0934ed36c99043a0d4466d6af7591061726: $$\begin{align*}
\Sigma_{z\mid y}^{-1} \mu_{z\mid y} = \Sigma_z^{-1} \mu_z + W^\top \Sigma_\epsilon^{-1}(y-b)
\end{align*}$$

ceeeaf4467bdaf1d7ec8d038ce7a7e01532760a1: $$\begin{align*}
\mu_{z\mid y} = \Sigma_{z\mid y} \left[ \Sigma_z^{-1} \mu_z + W^\top \Sigma_\epsilon^{-1}(y-b) \right]
\end{align*}$$

ee30b2b3b8484c3cb93980078b2fc9eaad155ee7: $$z^\top$$

0b5f259af96d04f8279f9110c8e549b1463ecf36: $$\Sigma_{z \mid y}^{-1}$$

b98d04adbe534731c843d8f95146ed0c226d64b3: $$\begin{align*}
\ln[p(z , y )] & = \ln[p(y \mid z) p(z)] \\
& = \ln p(y \mid z) + \ln p(z) \\
& = - \frac{1}{2}\left[ \underbrace{z^\top \Sigma_z^{-1}z + z^\top W^\top \Sigma_\epsilon^{-1} W z }_\text{quadratic} - \underbrace{2 \mu_z^\top \Sigma_z^{-1}z - 2z^\top W^\top \Sigma_\epsilon^{-1}(y-b)}_\text{linear}\right] + \text{const}

\end{align*}$$

95dddb10a860884d278baba3f2bc5a632cc5cc2c: $$\begin{align*}
\ln p(z) & = -\frac{1}{2}(z - \mu_z)^\top \Sigma_z^{-1}(z- \mu_z) + \text{const} \\[6pt]
& = -\frac{1}{2} \left[ \underbrace{z^\top \Sigma_z^{-1}z}_\text{quadratic} - \underbrace{2 \mu_z^\top \Sigma_z^{-1}z}_\text{linear} \right] + \text{const}
\end{align*}$$

34049237a80344a64cf71ffb447534ed54f87bfb: $$\begin{align*}
\ln p(y \mid z) &= -\frac{1}{2}(y-Wz - b)^\top \Sigma_\epsilon^{-1}(y -Wz - b) \\[6pt]
& = - \frac{1}{2}\left[ \underbrace{z^\top W^\top \Sigma_\epsilon^{-1} W z}_\text{quadratic} - \underbrace{2z^\top W^\top \Sigma_\epsilon^{-1}(y-b)}_\text{linear}\right] + \text{const}
\end{align*}$$

7b4504e1a2162ccf4ea2d678acfa30e207b1bd7f: $$z \in \mathbb{R}^L$$

0cdb93cf6495c6e1b65aaa2faba1bd17dd80d467: $$p(z\mid y) = \frac{p(z, y)}{p(y)}$$

7f31b2248f7d9e4c003bbcfa766f8366609ae103: $$\begin{align*}
\ln p(z \mid y) &= \ln p(z, y) - \ln p(y) \\
& = \ln p(z, y) + \text{const} \\
& = - \frac{1}{2}\left[ \underbrace{z^\top \Sigma_z^{-1}z + z^\top W^\top \Sigma_\epsilon^{-1} W z }_\text{quadratic} - \underbrace{2 \mu_z^\top \Sigma_z^{-1}z - 2z^\top W^\top \Sigma_\epsilon^{-1}(y-b)}_\text{linear}\right] + \text{const} \\
\ln p(z \mid y) &= - \frac{1}{2} \left[ \underbrace{z^\top\Sigma_{z\mid y}^{-1}z}_\text{quadratic} - \underbrace{2 z^\top \Sigma_{z\mid y}^{-1} \mu_{z\mid y}}_\text{linear} \right] + \text{const}

\end{align*}$$

%%
## Drawing
```compressed-json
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
```
%%