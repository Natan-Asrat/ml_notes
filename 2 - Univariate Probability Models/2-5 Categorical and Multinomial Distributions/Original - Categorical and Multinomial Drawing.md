---
excalidraw-plugin: parsed
tags:
  - excalidraw
---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
Categorical ^4f8FfU38

represent a distribution over a finite set of labels ^Azs75d99

we can use the categorical distribution, which generalizes the Bernoulli to           values ^yzt28MHl

categorical distribution ^x13gSwtl

discrete probability distribution with one parameter per class: ^23skitho

in other words, ^xjD8Uiub

Using one hot encodings: ^dsJuoil5

Multinomial ^0xRtZvcA

when we move from observing a single event, to analyzing a sequence of events, we introduce multiple trials. ^5t6gW1wz

rolling a    sided die once: Categorical ^dhsiYBjp

record how many times each of the     faces 
shows up across     independent die rolls: Multinomial ^c8FXJ01v

sum up all     trials, you create a new vector    where each position    counts how many times that specific category occurred ^YURDYEjg

Now    is no longer one-hot, but is “multi-hot”, since it has a non-zero entry for every value of    that was observed across all     trials ^UKfvXMzi

die landed on 2: ^e1oytZJD

The distribution of y is given by the multinomial distribution: ^OdlXnbPx

where     is the probability that side    shows up, and: ^MQl8p8AY

is the multinomial coefficient, which is the number of ways to divide a set of size ^FPc8QkFX

into subsets with sizes      up to  ^BQDfPlp6

If           the multinomial distribution becomes the categorical distribution ^prrXyj7z

i.e: ^f1aZmuBK

the set of trials: ^AGCUaXQg

One possible assignment: ^QJJJfJCP

Probability: ^Vsqc9Dks

How many such assignments are there? ^zVQIfTmU

Since each assignment has probability: ^0gyy66ME

The probability that category 1 occurs 2 times, category 2 occurs 2 times, and category 3 occurs 1 time is: ^CfPzlxCs

Softmax ^xn5st6j4

since multinomial distribution requires a probability for each category: ^fvHbsIcj

how can a model produce these probabilities?
 ^UqT8fY56

softmax function converts a vector of arbitrary real-valued scores (logits) into a valid probability distribution: ^Wu5SMWdw

For 3 categories, suppose the logits are: ^rhumrXYT

Log-sum-exp trick: ^xLN19YDN

In softmax: ^v7MXawxa

the denominator:  ^YXcV4gXe

can overflow ^2orxqMPG

i.e. ^c5GSo8Ur

for: ^8RFP7fZp

but for: ^cO2ME2Ir

So we use this identity: ^E7P3Q2kS

substitute  ^uAgrqU4L

we have: ^2Z5RDP0s

set m to the maximum: 1001 ^IolGOcjk

for  ^SE594y0c

it is common to choose ^m6uxFYot

calculating exp(1000) / (exp(1000) + exp(1001) + exp(1000)) will also give approximately 0.21 ^lqoqsy4r

For binary: ^jpHxvgux

we can just train the model to predict  ^vkVubXSB

if ^xu27w5mx

so we can define: ^JggIwftO

then use binary logistic regression with a single weight vector w: ^UskslaIL

Reveal ^AdeXRYZo

Reveal ^Sye2nVHC

Reveal ^cotZDqZ6

Reveal ^XV39zLph

Reveal ^BSZlb5rB

Reveal ^G6wHPeIZ

Reveal ^AxMEoPn3

Reveal ^vYm8mj8P

Reveal ^92V3ClSe

Reveal ^fZNlKjVH

Reveal ^bv27HJDS

Reveal ^vDzAPjwc

Reveal ^R70mCTD5

Reveal ^RBs8cmNz

Reveal ^qHvyB5cg

Reveal ^dc8nFLHw

Reveal ^6p7BJ4Yj

Reveal ^a9mdU7ZL

Reveal ^kWVsHNOy

Reveal ^eD0NmpZG

Reveal ^FLDInBKW

Reveal ^3jrLznSJ

Reveal ^1Uv3kpkH

Reveal ^YnD7tvN7

Reveal ^qPTyw1hj

Reveal ^4MXCOs21

Reveal ^5kwxUmdC

Reveal ^dZgMrvGi

Reveal ^3pOXUsDK

Reveal ^td1IDT6b

Reveal ^2oXmnY8B

## Embedded Files
496652df5c32f213b76149cbd33b1ce4de537232: $$y \in \left\{ 1, \dots, C\right\}$$

21029470df2b24ed87e292edf456ad9c672c07a2: $$C > 2$$

06eaf6c55bbdef1331e9c925d85e6d6c9c9fb03a: $$\text{Cat}(y \mid \theta) \triangleq \prod_{c=1}^C \theta_c^{\mathbb{I}(y=c)}$$

21a3c8463573fb72368d9471ce4b19681ee2fccb: $$p(y=c \mid \theta) = \theta_c$$

ddb7b65aa1038c455bd86a6f67ebe216ffe1e06f: $$\text{Cat}(y \mid \theta) \triangleq \prod_{c=1}^C \theta_c^{y_c}$$

d7aab2e153d77189c4ce9ffce53e9fcbcd2dc564: $$C$$

1e3dd35fe159e9a69bf9606d202be9cfcfd1a762: $$C$$

9a0166a6b80a7273bc3da692b2dbbcbc44327c20: $$N$$

6c5cdb23a6dbcdf5796f8e78eaf5b1d06b884be3: $$\mathbf{y}$$

bb414f0c8bd9bb25d04dee9fb269ca75d922687b: $$N$$

e8d6ab53b324368321259299279b725aae6ed913: $$c$$

b9e464ad60bbdaa94286621e6f534c955d3b7b6f: $$N_c$$

82cb5a2b7c1f784907e0938d09d6e0931660581c: $$\begin{cases} 1: 10 \\
2: 11 \\
3: 9 \\
4: 12 \\
5: 10 \\
6: 11
\end{cases} = \begin{bmatrix} 10 \\ 11 \\
9 \\
12  \\
10 \\
11 \\
\end{bmatrix}$$

046d0cdde873a07a22063539fe0b8e731dd5a830: $$\mathbf{y}$$

c59000378995be7770beaaad6e5eadfc1e944c30: $$c$$

81851bfa3b4df12380c5d7e9f2aafc4f87cbf34f: $$N$$

2382d4e20e3795a820019d6055a8f71484c1ded8: $$\begin{cases} 1: 0 \\
2: 1 \\
3: 0 \\
4: 0 \\
5: 0 \\
6: 0
\end{cases} = \begin{bmatrix} 0 \\ 1 \\
0 \\
0  \\
0 \\
0 \\
\end{bmatrix}$$

622357d68f85cc2a9eba1e5ea5163e0057978667: $$\mathcal{M}(y \mid N, \theta) \triangleq \begin{pmatrix} N \\ {y_1 \dots y_C} \end{pmatrix} \prod_{c=1}^C \theta_c^{y_c} = \begin{pmatrix} N \\ {N_1 \dots N_C} \end{pmatrix} \prod_{c=1}^C \theta_c^{N_c}$$

3d2eb32c7cbd1958f89093a8f5559a3ab10b5649: $$\theta_c$$

5da117695d8f624d78a7a4b6c7fffe3c9c6b6389: $$c$$

522ec6ee3c1d5ace08cb56cd0ea5cbdc90371535: $$\begin{pmatrix} N \\ {N_1 \dots N_C} \end{pmatrix} \triangleq \frac{N!}{N_1!N_2!\dots N_C!}$$

a4d343cd1a62a49060a93681323280ee986f4a22: $$N = \sum_{c=1}^C N_c$$

e81efdccce69285953cc51b35f3b4b084455a9ca: $$N_1$$

a6c6f0321988e855bf0fba070432571ebe6e0c3a: $$N_C$$

9b0032553cbac37a56fb10710cffc6f39d6e8e03: $$N = 1$$

f50fcfc5450fd7c7041fb5e5b162ccd6f0d9561f: $$N=5 \text{ trials}$$

927adb169c9ea0a00a8104936012dd9f5e4b21df: $$N_1 = 2 \text{ red balls}$$

a395c6ef3536a6f11ca85f3d2e36ae6471156f01: $$N_2=2 \text{ green balls}$$

a5094df76af71ab9e2d15a4f399f93ff6b079f1e: $$N_3 = 1 \text{ blue ball}$$

8834bfae29a2edbd9e64753e716addd4fe98044b: $$\{t_1, t_2, t_3, t_4, t_5 \}$$

52bb036c9e837e2961a86c6f9fda3fb86ede2d2d: $$S_1 = \{t_1, t_2\}, \quad S_2 = \{t_3, t_4\}, \quad S_3 = \{t_5\}$$

2091f61df61e3f413d5c8ec3a2cf179f3a7c7c5a: $$\begin{align*}
\theta_1 \cdot \theta_1 \cdot \theta_2 \cdot \theta_2 \cdot \theta_3 & = \theta_1^2 \cdot \theta_2^2  \cdot \theta_3 \\
& = 0.2^2 \cdot 0.5^2 \cdot 0.3 \\
& = 0.003
\end{align*}$$

c11d0810bc4ef726161afce587900277cee7af7d: $$\begin{pmatrix} N \\ {N_1 N_2 N_3} \end{pmatrix}  = \frac{
N!
}{
N_1 ! N_2 ! N_3 !
}= \frac{
5!
}{
2 ! 2 ! 1 !
} = 30$$

e5f6fa186da2bca3b4c517b3ccf2fa448aaaf49c: $$\theta_1^2 \cdot \theta_2^2  \cdot \theta_3$$

32ee3ae7271ffb8ea036e2c33d3e18d5ace294e4: $$\begin{align*}
\mathcal{M}(y \mid N, \theta) & =\mathcal{M}((2,2,1) \mid 5, (0.2, 0.5, 0.3))
\\ &= \begin{pmatrix} N \\ {N_1 N_2 N_3} \end{pmatrix} \prod_{c=1}^{C} \theta_c^{N_c} \\
& = \frac{
5!
}{
2 ! 2 ! 1 !
} \theta_1^2 \cdot \theta_2^2  \cdot \theta_3 \\
& = 30 \cdot 0.003 = 0.09
\end{align*}$$

b9b21d046db299d211ac7afbaa3523c7932ae5c4: $$\theta_1 = 0.2$$

675111b7d21832b217962ee3424417e8a03515f5: $$\theta_2 = 0.5$$

e8bab772a065984476be27c97ad9dc77597d75a5: $$\theta_3 = 0.3$$

01a219c8b19eb7a3532935689df7182b49f0349a: $$\theta = (\theta_1, \dots, \theta_C)$$

b87fbfbfbb0315cc3ffdbe14ba23f2171edcb260: $$\sum_{c=1}^C \theta_c = 1$$

9382de9eaa11a93b069373a64b396edb55b8cbfe: $$p(y \mid x; θ) = \text{Cat}(y\mid \text{softmax}(Wx+ b))$$

a4a685836e9793daa4b5cbb40eff9be82453817a: $$\text{softmax}(a)_c = \frac{
\exp(a_c)
}{\sum_{c^\prime=1}^C \exp(a_{c^\prime})

}$$

a8d2223c19fb2475f49ed01c6a3168d96f8bad2e: $$p(y = c \mid x; \theta) = \frac{\exp(a_c)}{\sum_{c^\prime =1}^C \exp(a_{c^\prime})}$$

36b835977675b2700d81656b9a180aa00e72e146: $$a = (a_0, a_1, a_2)$$

401d575f6eaa9566d54f6098de3aaa3c442c3142: $$p(y = 0 \mid x; \theta) = \frac{\exp(a_0)}{\exp(a_0) + \exp(a_1) +\exp(a_2)}$$

993d6f63388326eba95f17c1025a94a8df6ac4b9: $$p(y = 1 \mid x; \theta) = \frac{\exp(a_1)}{\exp(a_0) + \exp(a_1) +\exp(a_2)}$$

379d2c20aee78ec2be99c536067ae25ec4dc66e0: $$p(y = 2 \mid x; \theta) = \frac{\exp(a_2)}{\exp(a_0) + \exp(a_1) +\exp(a_2)}$$

b598e6db88cfd0ae8c704a8d2d10ffe9dd547fcd: $$\text{softmax}(a)_c = \frac{
\exp(a_c)
}{\sum_{c^\prime=1}^C \exp(a_{c^\prime})

}$$

43fdd475ff6cdba0a2214af2c7de3853f166d91b: $$\sum_{c^\prime=1}^C \exp(a_{c^\prime})$$

11252a49e6620d939938d1fe94f9514aa1440605: $$a = (1000, 1001, 1000)$$

48d106edb6519033f246419ad966b875938ba850: $$\sum_{c^\prime=1}^C \exp(a_{c^\prime}) = \exp(1000) + \exp(1001) + \exp(1001)$$

3d939dc9774f7dc429353e6bbd6fbd19da522da0: $$a = (0, 1, 0)$$

3aa33c58e2a7e10b35cba4a573aac4d1ea140f6e: $$\sum_{c^\prime=1}^C \exp(a_{c^\prime}) = \exp(0) + \exp(1) + \exp(0) \approx 4.72$$

dd6e9b1e3d585d68717414e8f62ad2cae71210ff: $$\ln \sum_{{c^\prime}=1}^C \exp(a_{c^\prime}) = m + \ln \sum_{{c^\prime}=1}^C \exp(a_{c^\prime} - m)$$

df0f936167908792bd198cc0b6dbe863fd7f38c1: $$\operatorname{lse}(a) = \ln \sum_{c^\prime=1}^C \exp(a_{c^\prime})$$

4869f5ccec0ebc9652b6700d4a06290bac2bcd8f: $$\sum_{c^\prime=1}^C \exp(a_{c^\prime}) = \exp(\operatorname{lse}(a))$$

44e3f8ee184ac2d8e1c71294a206350416f243f9: $$\begin{align*}
\text{softmax}(a)_c &= \frac{
\exp(a_c)
}{\sum_{c^\prime=1}^C \exp(a_{c^\prime})

} \\[6pt] 
&= \frac{
\exp(a_c)
}{\exp(\operatorname{lse}(a))

} \\[6pt]
&= \exp(a_c - \operatorname{lse}(a))
\end{align*}$$

cb2497c234e8b54c4b3c78b8f705dcdfea24c3ed: $$\begin{align*}
\text{softmax}(a)_c &= \exp \left( a_c - \operatorname{lse}(a) \right)\\[6pt]
&= \exp \left(a_c - \ln \sum_{c^\prime=1}^C \exp(a_{c^\prime}) \right) \\[6pt]
&= \exp \left(a_c - (m + \ln \sum_{c^\prime=1}^C \exp(a_{c^\prime} - m)\right) \\[6pt]
&= \exp \left(a_c - m - \ln \sum_{c^\prime=1}^C \exp(a_{c^\prime} -m) \right)
\end{align*}$$

f321708e115af696852d0dc5afb58792f5517fa5: $$\begin{align*}
\text{softmax}(a)_c &= \exp \left( a_c - \operatorname{lse}(a) \right)\\[6pt]
&= \exp \left(a_c - 1001 - \ln \sum_{c^\prime=1}^C \exp(a_{c^\prime} - 1001) \right)
\end{align*}$$

139f54d7f71d8eaae62e9d32241eaf7fc77d9ced: $$a_0 = 1000$$

b4ab69752d9e461e7b6211f2b0cbbad80ef3c3bd: $$\begin{align*}
\text{softmax}(a)_0 & = \exp \left(1000 - 1001 - \ln \sum_{c^\prime=1}^C \exp(a_{c^\prime} - 1001) \right) \\[6pt]
& = \exp \left( -1 - \ln(\exp(1000 - 1001) + \exp(1001 - 1001) + \exp(1000 - 1001))  \right) \\[6pt] 
& = \exp \left( -1 - \ln (\exp(-1) + \exp(0) + \exp(-1)) \right) \\[6pt]
& = \exp \left(-1 - \ln(1.73) \right) \\[6pt]
& = \exp \left( -1 - 0.55 \right) = \exp \left( -1.55 \right) = 0.21
\end{align*}$$

8db39364bb69f339d08ee47cfb578b0d6f84a179: $$m= \text{max}_c a_c$$

810a10716dacf3fa7e6a4b56cce8fa17cd464a42: $$\text{softmax}(a)_1 = \frac{\exp(a_1)}{\exp(a_0) + \exp(a_1)} = \frac{1}{1 + \exp(a_0 - a_1)} = \sigma(a_1 - a_0)$$

d6414e6db6f035ab47aad82faf6a576734747b32: $$a = a_1 - a_0$$

9f074cf9d1857d47123514904a155fd461189f4e: $$a_0 = w_0^\top x + b_0$$

a60a83e2ed2fc19ba688f9804fd7c547227300c5: $$a_1 = w_1^\top x + b_1$$

40b41ced1be24af1b9f24db63853d39656306311: $$\begin{align*}
a_1 - a_0 & = (w_1^\top x + b_1) - (w_0^\top x + b_0) \\
& = (w_1 - w_0)^\top x + (b_1 - b_0)
\end{align*}$$

321cb6c2b010008c2cb225b14a52b10d79edbbf5: $$w = w_1 - w_0$$

380cc5cafafa0c8d036b650662c7e93611a1e63c: $$b = b_1 - b_0$$

c672b9b108ac9eda586b31ae4263f314528fc060: $$p(y=1 \mid x) = \sigma(w^\top x + b)$$

%%
## Drawing
```compressed-json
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
```
%%