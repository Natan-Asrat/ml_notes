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

0b5f259af96d04f8279f9110c8e549b1463ecf36: $$\Sigma_{z \mid y}$$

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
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=
```
%%