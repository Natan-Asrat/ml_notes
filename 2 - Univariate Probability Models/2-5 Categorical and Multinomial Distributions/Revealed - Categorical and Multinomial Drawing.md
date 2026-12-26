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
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=
```
%%