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
    
    hidden factors x W -> expected measurement -> add noise -> observed y
    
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
\Sigma_{zy} & = \Sigma_z W^\top \\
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