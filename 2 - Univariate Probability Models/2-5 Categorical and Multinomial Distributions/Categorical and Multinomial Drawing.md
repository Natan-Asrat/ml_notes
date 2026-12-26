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

48d106edb6519033f246419ad966b875938ba850: $$\sum_{c^\prime=1}^C \exp(a_{c^\prime}) = \exp(1000) + \exp(1001) + \exp(1000)$$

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