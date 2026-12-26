---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
Bayesian Hypothesis Testing ^E9B5OraJ

suppose we have several candidate (parametric) models (e.g., neural networks with different numbers of layers),
how do we choose the “right” one? ^ooXJKXXZ

For two models      and  ^dbVnhvlc

assign the first model as a null hypothesis and the second as the alternative hypothesis ^0QRRnHPz

the question becomes: which hypothesis is more likely true? ^fsx5hG42

for 0-1 loss, pick M1 if  ^SrRYOM9l

or equivalently ^wbSUdWm9

If we use the same prior for both: ^Wie6w8ay

choose M1 if: ^bFZvIsU2

this ratio is called the Bayes factor. ^hUVzY3us

Jeffrey's scale of evidence for interpreting Bayes factors: ^sZx1OdHS

Bayes Factor ^YOvGzJjQ

Interpretation ^0cyH7eLL

Decisive evidence for ^ab3QtOes

Strong evidence for ^7xrwHtOI

Moderate evidence for ^9OrR1rNA

Weak evidence for ^dV69pjgE

Weak evidence for ^pdEudGqc

Moderate evidence for ^UOpl70VF

Strong evidence for ^lo8Be6ji

Decisive evidence for ^cL2D06dj

If we have more than 2 models, to pick the most likely model, perform Bayesian Model Selection: ^Rerr5svL

for 0-1 loss: ^SwbyQov5

pick the most probable model (MAP) ^TMvCXePj

where ^NDcpn6dq

is the posterior over models ^9HcC8VZF

if we choose a uniform prior:  ^sWBfEB2X

the MAP model becomes: ^NMktOIjy

where ^5E2tcpkB

this is the likelihood of the data averaged over all possible parameter values, weighted by the prior. 
If all settings of   assign high probability to the data, then this is probably a good model. ^eCVrM2Y7

Occam’s razor ^PC1xOgLn

If two models can explain the data well but one is a simpler model, we should pick it: ^ryauhZaz

both ^ndxXa274

and ^okgY45KL

are large ^hPEO9N3O

think of all a model’s parameters together as a single vector ^Pvb65e4W

a single point in this space represents one specific setup of the model ^lHh6iTac

a simple model uses fewer dimensions, 
and we are spreading the prior probability over a much smaller space.
 
a complex model uses many dimensions, 
making its prior density at any given point much smaller. ^gaRcfIWY

for good parameters, with the complex model, 
the prior is less and thus the marginal likelihood is less ^mLxxisEj

the marginal likelihood will prefer the simpler model
This is called the Bayesian Occam’s razor effect. ^vo5BcXWQ

Marginal Likelihood and LOO-CV ^Bp2CfQsz

Predicting an entire dataset all at once is mathematically identical to predicting every single data point one at a time, conditioned on everything you have learned from the past points, 
and multiplying those probabilities together ^sKhE4BC1

combine  ^Tugivt82

with  ^NISfn9sr

to get: ^BYhi3UQM

and  ^98ENlSQz

We don't know the exact value of    so use the Law of Total Probability. ^k713xQz0

introduce     by calculating predictions for every possible value of
and then taking a weighted average. ^oNNArN59

then using the chain rule... ^Qt8ZsuA2

since the belief about    doesn't depend on the new x value: ^KbtFVeDK

Reorder to get: ^t0A2Q87z

once you are given a specific set of parameters
you have all the rules needed to predict
drop the term  ^Lltb5bsn

we approximate the parameter posterior using a Dirac delta function: ^IqNP9RYU

log of the product is the sum of the log probabilities: ^OgHejMVH

This is similar to a leave-one-out cross-validation estimate of the likelihood, which has the form: ^8R6YX116

Sequential Likelihood trains the model strictly on past data (        ) to predict the next point    . LOO-CV trains the model on all data except point    , using both past (         ) and future (         ) points, to predict that held-out target  ^IIExljlX

If the model is overly complex, it overfits the early N-1 points too aggressively. When it tries to predict the missing point, its estimate ends up far off target. ^NkGwDqGC

And thus will also get a low cross-validation score. ^T2goPDD1

can be difficult to compute, since it requires marginalizing over the entire parameter space ^conlBj8h

The marginal likelihood ^dQhEwUYJ

Information Criteria ^v64gK4EG

It can also be sensitive to the choice of the prior ^O6cqjf2L

Alternative: ^63VxgL32

is a complexity penalty term added to the negative log likelihood (NLL) ^Mi6e7Xnj

Scale the NLL by 2 to get the deviance (mathematically easier for certain Gaussian models): ^p4IEbaab

Bayesian Information Criteria: ^0273ljyl

a simple approximation to the log marginal likelihood ^Vr2GIML8

where     is the Hessian of the negative log joint ^jQifG2SW

if we have a uniform prior, the BIC score is: ^id4wcUfZ

where ^l4kft66W

multiply by -2 to get the BIC loss that we minimize: ^Zb2MUrpn

Akaike information criterion: ^chV0pbB4

penalizes complex models less heavily than BIC, 
since the regularization term is independent of N ^Q21shm55

Minimum description length ^TYn6mg5P

Choosing models this way is known as the minimum description length or MDL principle ^5fcPUFlx

the idea is that if i had to communicate the dataset to you, 
would it take fewer bits to tell you the simple model and then the remaining errors
or to tell you the complicated model and the remaining errors ^viwnG0DS

has the same form as BIC ^mGyMOH31

Watanabe–Akaike information criterion ^Rvg2hrIF

replaces the plug-in approximation to the marginal log likelihood ^y6lVQq5f

with the expected log pointwise predictive density ^FDN8mhkn

the complexity term is defined as: ^mQgkEOVi

(usually approximated by Monte Carlo) ^GkxDOlcD

(usually approximated by Monte Carlo) ^cJuRWIGE

WAIC loss: ^dcHZg8gZ

it is generally better to use WAIC for model selection ^2IZXd6qT

Example: Two competing models of a coin ^W4r0goH8

Imagine we have two scientists, each proposing a different model for how the coin behaves. ^UQyHcAF8

says: ^bFZzLXYv

"This coin produces heads with probability 0.5" ^6CTzWzAS

"This coin produces heads with probability 0.75" ^hwQrFruC

says: ^VCJb4hjn

Before collecting data: we believe coins are usually fair ^oPO5c1Lm

and ^itt1ow8C

This is our prior belief about the models ^Ie7LIIDA

After 20 coin tosses: 15 H, 5 T ^wnDj1WRO

After seeing the data, which model is more plausible? ^Q6QVMhjq

compare  ^y9ZCPOZA

and  ^GtATzHAV

then choose the maximum (more probable given the observed data) ^rd6Msf2I

If we have data: 75 H, 25 T, thats even more evidence for  ^rcwrrlM4

for our earlier example: ^HDy4Kh8Q

the term ^KVtt0TMN

is the Bayes Factor, thus ^E05NT5pX

for 15H, 5T: ^AHQbckCw

for 75H, 25T: ^SzmWVIKc

(0-1 loss as in choosing the wrong model costs 1, else 0) ^lHOJhWnh

(Strong evidence for        ) ^Tq2uxL7H

(Decisive evidence for        ) ^TVDRxW5H

choose  ^jQkQr7LB

If we had an asymmetric loss: ^1GGzrKeB

choose  ^ExA45DSx

Simple model costs $10 to run. ^i0CoSUrE

Big model costs $100 to run. ^treF8TZY

A wrong prediction costs extra $200. ^y7QWnna9

A correct prediction has no extra costs. ^pLeb1xSR

True 
Model ^BsJesCJz

The model we used ^K8YjzHtO

$10 ^MofF5gGx

$210 ^7mwN8m8u

$300 ^9BDeFGQ0

$100 ^vZR8fKr9

The posterior expected risk of choosing the simple model is: ^ZYPMlZI2

The posterior expected risk of choosing the big model is: ^LTusxrVU

Choose the big model if: ^vn1n9MlZ

If we use an estimate for the parameters: ^6zsg3hS2

Why conditioning by m matters even when we have   : ^2thKovwM

suppose:  ^ZSq4xseX

We can have the same-looking parameter vector but different models, 
because m determines how those parameters are used to model the data ^07OgUXMf

the models use the parameters differently, 
so they produce different predictions for the same x. ^O2xEgwYB

another example: ^3meKdyvw

using ^tHUzSq9f

for ^dsAgFt85

for ^Dy7zO7FZ

thus ^eLXLcJgg

for a uniform prior: ^j7BDZFv8

Here     and    are only being used to represent the best-fitted parameter values for the models.
It does not mean that we have replaced the parameter prior with a Dirac delta when computing the true marginal likelihood; the marginal likelihood still averages over the full parameter space. ^XtYWiIq5

## Embedded Files
3298688452e39ef7fc23f07907c3f0bc4d8dadf1: $$M_0$$

dd79cf508b0e4ec6136e8725443029600868e22d: $$M_1$$

1c8eaa60efd534ba65d81c03367f0e182f82d4c4: $$p(M_1 \mid \mathcal{D}) > p(M_0 \mid \mathcal{D})$$

0ed3171c11cb6431a72d74484e0851441e215c32: $$\frac{p(M_1 \mid \mathcal{D})}{ p(M_0 \mid \mathcal{D})} > 1$$

66a51572829e44be72e8829949f0afe9a3d64937: $$p(M_1) = p(M_0) = 0.5$$

acf688b98f6fc667589d31e0d65a040b52e6e856: $$\frac{p(\mathcal{D} \mid M_1)}{ p(\mathcal{D} \mid M_0 )} > 1$$

e502d0d0e2cc44778006fdd0d73f9d68838eaaa2: $$M_0$$

4ed82fc00fce2993d795d997aebc5cac88b6931d: $$M_0$$

a5fef3f829aaa24e1aced4991e7b6ad3897e268d: $$M_0$$

1b5138582af520d6597e691f275fdacea7f0881d: $$M_0$$

ecfdb45b62e9de12e84f9ea3e872ef80f264db9a: $$M_1$$

ce84f2aa7bf43e3aa2c9d0ffac9db2aceed38f4b: $$M_1$$

60c34e514435050ec7d50f284c98ce26c9ad9862: $$M_1$$

e93e5f33b7e453211ca7f2963cfd2a7766bac07e: $$M_1$$

75144b1211dce39138ad89fb7d529422affdb4d6: $$BF < 1/100$$

0d59195bfbe7145ad7d212137f1b2570ff5a7992: $$BF < 1/10$$

aaf5251011c1f09bd9dff086825578e7cb68ca37: $$3 < BF < 10$$

8a58d530c644a2ac62afc15a129ec628451eacd7: $$BF > 10$$

657548f8afc6d9b60da4e951ed5f22e2655ffb67: $$BF > 100$$

772023c5f0f927f7ba85c63afd0a4138a3af80d4: $$1/10 < BF < 1/3$$

b8be96cf2173f50330c17a5782b547d561c30e26: $$1 < BF < 3$$

0f5975eba20f9a1c22f2f3376f484d24701c616a: $$1/3 < BF < 1$$

9553b96741c4a6c45dffc70ff117ff4f3bdcd660: $$\hat{m} = \operatorname*{argmax}_{m \in \mathcal{M}} \ p(m \mid \mathcal{D})$$

c642f78580b5ca020522948d16587466028f8278: $$p(m \mid \mathcal{D}) = \frac{p(\mathcal{D} \mid m)p(m)}{\sum_{m\in \mathcal{M}} p(\mathcal{D} \mid m)p(m)}$$

1783c504ba39bb9a84cd1c86737376190692d116: $$p(m) = \frac{1}{\lvert \mathcal{M} \rvert}$$

01c4c5c581bfe6b7f5facf8bfe6eaaddf1903651: $$\hat{m} = \operatorname*{argmax}_{m \in \mathcal{M}} \ p(\mathcal{D} \mid m)$$

fd6adf69b6e54554b5c6afda128cf4d27dbb2354: $$p(\mathcal{D} \mid m) = \int p(\mathcal{D} \mid \theta, m)p(\theta \mid m)d\theta$$

873e8424320490c9a4ad7b1b5ab1684cdc705676: $$\theta$$

937914e802d89ff94c4d31e8d73907eeb201c520: $$p(\mathcal{D} \mid \hat{\theta}_1, m_1)$$

65882ca3ddc5f07358bb75aa258e5028a09432d1: $$p(\mathcal{D} \mid \hat{\theta}_2, m_2)$$

de6fb5944b29b396a20af091314eefa8a0311db7: $$p(A, B, C) = p(A) \times p(B \mid A) \times p(C \mid A, B)$$

3772061e6d96c95d1052a32cdbcefe3ac917689a: $$p(\mathcal{D} \mid m) = \prod_{n=1}^{N} p(y_n \mid y_{1:n-1}, x_{1:n}, m)$$

f72d78c117b24873040b1ef1a196c1a6e646abfa: $$y_{1: n-1}$$

f9b28d7b8d3435eded7c18beb812a3f4ce9d6452: $$x_{1:n}$$

d31be8c1234f77bae9e1bf742ac1ce25f635f702: $$D_{1:n-1}$$

04eac3ba245692864d7718e5d4316f0bd98e81c9: $$x_n$$

557717b205777c316d716cd6f97b8c28eec178a9: $$p(\mathcal{D} \mid m) = \prod_{n=1}^{N} p(y_n \mid x_n, \mathcal{D}_{1:n-1}, m)$$

9ea9fcacb7e99d385547a1d0568ed3f16f4c19de: $$\theta$$

faaf0303db699dc67dd628288c6f18dc92d68410: $$\theta$$

dd178e37272ed8b4b853b97f9162ace73d86892f: $$\theta$$

346d6c1802d51400fbd088060558a4db0791fd14: $$\begin{align*}
p(y_n \mid x_n, \mathcal{D}_{1:n-1}, m) &= \int p(\boldsymbol{\theta}, y_n \mid x_n, \mathcal{D}_{1:n-1}, m) \, d\boldsymbol{\theta} \\
&= \int \underbrace{p(\boldsymbol{\theta} \mid x_n, \mathcal{D}_{1:n-1}, m)}_{\text{First: belief about } \boldsymbol{\theta}} \cdot \underbrace{p(y_n \mid \boldsymbol{\theta}, x_n, \mathcal{D}_{1:n-1}, m)}_{\text{Second: predict } y_n \text{ given } \boldsymbol{\theta}} \, d\boldsymbol{\theta}

\end{align*}$$

eea8a88353061e05d307e5365e9eb5e6a8d62af7: $$\theta$$

2c5890c1e63f447588c76ce920b833fe8e2e3221: $$\longrightarrow p(\boldsymbol{\theta} \mid \mathcal{D}_{1:n-1}, m)$$

c50e0dd25377df2a2d0ad6cc830216e418bceff5: $$p(y_n \mid x_n, \mathcal{D}_{1:n-1}, m) = \int \underbrace{p(y_n \mid x_n, \boldsymbol{\theta})}_{\text{Likelihood under } \boldsymbol{\theta}} \; \underbrace{p(\boldsymbol{\theta} \mid \mathcal{D}_{1:n-1}, m)}_{\text{Belief in } \boldsymbol{\theta} \text{ from past data}} d\boldsymbol{\theta}$$

8e0f08eedd45c1d0dd9b593b68355527c4f0740b: $$\theta$$

691592b1752a243a6f8dafb967f2ddaf91509b30: $$y_n$$

8fcc56a36a8b16a3cbe95a1e1937f0172ea3c4c0: $$\mathcal{D}_{1:n-1}$$

e26552664aecbb9153e4b1235345ac4f508c5ae7: $$\longrightarrow p(\boldsymbol{y} \mid \theta, x_n, m)$$

8846db8ec52847a1c3bddc5256593ad2f34dea6c: $$p(y \mid x, \mathcal{D}_{1:n-1},m) \approx \int p(y \mid x, \theta) \delta(\theta - \hat{\theta}_m(\mathcal{D}_{1 : n-1}))d\theta = p(y \mid x, \hat{\theta}_m(\mathcal{D}_{1 : n-1}))$$

037d5c875b28ed22f195b8fc30776b72a04facf8: $$\log p(\mathcal{D} \mid m) \approx \sum_{n=1}^N \log p(y_n \mid x_n, \hat{\theta}_m (\mathcal{D}_{1 : n-1}))$$

942d09a63604cd15a77b68a8c2f87933e7eb11c2: $$\text{LOO-CV} = \frac{1}{N} \sum_{n=1}^N \log p\left(y_n \mid x_n, \, \hat{\boldsymbol{\theta}}_m(\mathcal{D}_{1:n-1, \, n+1:N})\right)$$

2cc3ccd3968f1e427987049882f85bdd68cb545b: $$\mathcal{D}_{1:n-1}$$

da100e7f215a0dba6e024a8a7f372e3051400073: $$y_n$$

cd899318b49d46656b1b65293aa7bf69c2908938: $$n$$

4cad7dabaa324ee9fa33d29549327537e48e5091: $$\mathcal{D}_{1:n-1}$$

8e0c61fabadb77faa8d77d2d716b66c611a54f4e: $$\mathcal{D}_{n+1:N}$$

bb23235503680e357b7886bcc726aec56617fe43: $$y_n$$

5d27958b124f8118d9378a557db1cf1688e5b525: $$p(\mathcal{D}\mid m) = \int p(\mathcal{D}\mid \theta, m) p(\theta \mid m) d\theta$$

d2436216f1fc9b21538b5a61cbd47e514e9b2e42: $$\mathcal{L}(m) = - \log p(\mathcal{D} \mid \hat{\theta}, m) + C(m)$$

cad8f74e7c295ba4373f47e37728212a32f5b212: $$C(m)$$

42597cddebdbd15bbec049cc6a99bf567c2b7158: $$\text{deviance}(m) =−2 \log p(\mathcal{D} \mid \hat{\theta},m)$$

8e30d684c41a63b4b80a7e009fa53ea54dd919e3: $$\log p(\mathcal{D} \mid m) \approx \log p(\mathcal{D} \mid \hat{\theta}) - \frac{1}{2}\log \lvert \mathbf{H} \rvert$$

6b0b290c5938969f610e0faf6f8d1aa25691edd9: $$\mathbf{H}$$

1862877bce27201e99f4d002e6a37dacc6db5549: $$- \log p (\mathcal{D}, \theta)$$

17b4bc166664321ab2c2eeff9e93a3466ab6abb2: $$J_{\text{BIC}}(m) = \log p(\mathcal{D} \mid m) \approx \log p(\mathcal{D} \mid \hat{\theta}, m) - \frac{D_m}{2} \log N$$

2722d3f7f00f4d7352f8b4107fa860703c12204b: $$D_m = \dim(\theta)$$

60e59726a130e835433045b8050c8352d5ae1f2f: $$\mathcal{L}_{\text{BIC}} (m) = -2\log p(\mathcal{D} \mid \hat{\theta}, m) + D_m \log N$$

112d9eeb56bec80c69f955e90786be51113f80a1: $$\mathcal{L}_{\text{AIC}}(m) = -2 \log p(\mathcal{D} \mid \hat{\theta}, m) + 2 D_m$$

302935bff9bbb0af5f0e5a6cb0a1384970621009: $$= \underbrace{-2 \log p(\mathcal{D} \mid \hat{\theta})}_{\text{data description}}  \ + \underbrace{L(M)}_\text{model description}$$

4c51a92a72810a0eddce46836806d111455e0fdb: $$\mathcal{L}_{\text{MDL}} (m) = -\log p(\mathcal{D} \mid \hat{\theta}, m) + \frac{D_m}{2} \log N$$

f3452df4ff657eea66813322ad6773c5be891ee0: $$\sum_n \log p(y_n \mid \hat{\theta}, m)$$

0f37a9016c3addeab1d2b91d9034b287f9918987: $$\sum_{n=1}^N \log p(y_n \mid \mathcal{D}, m) = \sum_{n=1}^N \log \mathbb{E}_{\theta \mid \mathcal{D}, m} [p(y_n \mid \theta, m)]$$

74a7a3200860415d35fbef4bbc9a24cfb2753afc: $$C(m) = \sum_{n=1}^N \log \mathbb{V}_{\theta \mid \mathcal{D}, m}  [p(y_n \mid \theta , m)]$$

4418d1f3b5ca66fd81d40d8963d70651bd905011: $$\mathcal{L}_{\text{WAIC}} (m) = -2\text{LPPD} (m) + 2C(m)$$

4630991baf6d0af911d6878d1d2c0fe9ab56e892: $$M_{0.5}$$

45df3cec3c63927a574aec0e599d57491845ccef: $$M_{0.75}$$

fc4513cc89b3a9d579171e8f26fe2ab5d8cb2b7f: $$p(M_{0.5}) = 0.8$$

917f38f6dafeae6227e47bfb6226bfa934785b9c: $$p(M_{0.75}) = 0.2$$

9f1f0270bc0b810efbf990d9642c7b70674c03c5: $$p(D \mid M_{0.5}) = \begin{pmatrix} 20 \\ 15 \end{pmatrix} (0.5)^{15} (0.5)^{5}$$

ee6e6cca2f1a12bbe24ee509f4354a9964874c13: $$p(D \mid M_{0.75}) = \begin{pmatrix} 20 \\ 15 \end{pmatrix} (0.75)^{15} (0.25)^{5}$$

3f7c54774856ad8bed181d6f54350ac77dd09958: $$p(D \mid M_{0.75}) > p(D \mid M_{0.5})$$

68a2b878c4aa0baa4937e675b9d3464ee386138a: $$p(M_{0.5} \mid \mathcal{D})$$

d2d6ae189df9f857251313f7e21887c6e02a23c7: $$p(M_{0.75} \mid \mathcal{D})$$

83b0dd3ebd920b8b36293fbaa1984cf15ddd1572: $$p(M_{0.5} \mid \mathcal{D}) \propto p(\mathcal{D} \mid M_{0.5})p(M_{0.5})$$

64eb74a026d6acb77f89c316ff04652f38c3d3fe: $$p(M_{0.75} \mid \mathcal{D}) \propto p(\mathcal{D} \mid M_{0.75})p(M_{0.75})$$

bfe3cb4fe7597406fc7715faed5f11d95d79f84f: $$M_{0.75}$$

665cee396521363b285e2df8e8b6d5bc623615bb: $$\frac{p(M_{0.75} \mid \mathcal{D})}{p(M_{0.5} \mid \mathcal{D})} = \frac{p(\mathcal{D} \mid M_{0.75})p(M_{0.75})}{p(\mathcal{D} \mid M_{0.5})p(M_{0.5})}$$

3daf6fb864ebad50619d8008bc175c07e0642c66: $$\frac{p(\mathcal{D} \mid M_{0.75})}{p(\mathcal{D} \mid M_{0.5})}$$

06934850136cdfeccfd960bb23cab32e8ca194b6: $$\frac{p(M_{0.75} \mid \mathcal{D})}{p(M_{0.5} \mid \mathcal{D})} = BF \cdot \frac{p(M_{0.75})}{p(M_{0.5})}$$

2184a43a49fddafb7cade9a5b30c0b4e0c5c4d58: $$\begin{align*}BF &= \frac{p(\mathcal{D} \mid M_{0.75})}{p(\mathcal{D} \mid M_{0.5})} = \frac{
\begin{pmatrix} 20 \\ 15 \end{pmatrix} (0.75)^{15} (0.25)^{5}
}{
\begin{pmatrix} 20 \\ 15 \end{pmatrix} (0.5)^{15} (0.5)^{5}

}\\[6pt]
& = \frac{(0.75)^{15} (0.25)^{5}}{(0.5)^{15} (0.5)^{5}} \approx 13.68
\end{align*}$$

efc70417843ae39f233aefe1096cffb264aad981: $$\begin{align*}BF &= \frac{p(\mathcal{D} \mid M_{0.75})}{p(\mathcal{D} \mid M_{0.5})} = \frac{
\begin{pmatrix} 100 \\ 75 \end{pmatrix} (0.75)^{75} (0.25)^{25}
}{
\begin{pmatrix} 100 \\ 75 \end{pmatrix} (0.5)^{75} (0.5)^{25}

}\\[6pt]
& = \frac{(0.75)^{75} (0.25)^{25}}{(0.5)^{75} (0.5)^{25}} \approx 4.8 \times 10^5
\end{align*}$$

0b28b8cb05c65d76d309cb2434d65f41a9115fca: $$\frac{p(M_{0.75} \mid \mathcal{D})}{p(M_{0.5} \mid \mathcal{D})} \approx 13.68 \cdot \frac{0.2}{0.8} = 3.42$$

02bdadd51ff93cd40e5f76777e5179279ad2fb81: $$\frac{p(M_{0.75} \mid \mathcal{D})}{p(M_{0.5} \mid \mathcal{D})} \approx 4.8 \times 10^5 \cdot \frac{0.2}{0.8} = 1.20 \times 10^5$$

1e062c19bfc819e0e67f606f76012485356c9660: $$M_{0.75}$$

087121f8dbb316678b5e11b023dee8a182f15665: $$M_{0.75}$$

59d853b695c5295c32647b7e7029f5af323bb3d7: $$M_{0.75}$$

3ea949e6da23f201d5df9b918020ee5b17286883: $$M_{0.75}$$

483184d63a061f10c0621afa75f76f192d88860e: $$M_\text{small}$$

dce7009bb7ee1c6d7acc47e0f57112d17d690a13: $$M_\text{big}$$

4a3881078007cdfa749c81f13765dd8056735677: $$M_\text{small}$$

c90fdc0e0ec18ce1837dfcd52f5f95fcabf7c5af: $$M_\text{big}$$

1575eb0bbe03f24cb004cf2dab4307d9f723d1ec: $$R(M_s\mid D) = 10 \cdot p(M_s\mid D)+210 \cdot p(M_b\mid D)$$

b53c0ba2e1d21cc3c65e802248634bff692de992: $$R(M_b\mid D) = 300 \cdot p(M_s\mid D)+ 100 \cdot p(M_b\mid D)$$

6dabdcde022ee2c73e1e035f2c9b5651b534a25d: $$R(M_b \mid \mathcal{D}) < R(M_s \mid \mathcal{D})$$

e0a21c85b4556f25e5866e91967a6fbcf68222bc: $$300 \cdot p(M_s\mid D)+ 100 \cdot p(M_b\mid D) < 10 \cdot p(M_s\mid D)+210 \cdot p(M_b\mid D)$$

b6c9eb9e54dfba432a9de45a625d78bde15fdcb7: $$\frac{p(M_b\mid D)}{p(M_s\mid D)}  > \frac{290}{110} \approx 2.64$$

353014eccddc48c917f11761c995a87591f49b90: $$\begin{align*}
p(\mathcal{D} \mid m) &= \int p(\mathcal{D} \mid \theta, m)p(\theta \mid m)d\theta =  \int p(\mathcal{D} \mid \theta, m)\delta(\theta - \hat{\theta}_m)d\theta \\
& = p(\mathcal{D} \mid \hat{\theta}_m, m)
\end{align*}$$

7a489af75a009be2142c0412c3be67dbff83789c: $$\hat{m} = \operatorname*{argmax}_{m \in \mathcal{M}} \ p(\mathcal{D} \mid m)  = \operatorname*{argmax}_{m \in \mathcal{M}} \ p(\mathcal{D} \mid \hat{\theta}_m, m)$$

328d26409f243bc339052ed3131851c70846a6d4: $$\theta$$

656dd6b1c7c860b7c676d61bc641088e30e89e39: $$\theta = (100, 50)$$

add3b8d4add636b9f942c3557e265d8539dd039a: $$M_1 : y = 100x + 50$$

c68921effcf0236b14e2135dfbd2eab1e73b3569: $$M_2 : y = 100e^x + 50$$

3a677eeb536beb0ff4b8dc8665a1f1c923a9b69f: $$M_1:\quad
p(H\mid\theta,M_1)=\theta,
\qquad
p(T\mid\theta,M_1)=1-\theta$$

4be62aaa6346bb08726ea5c9347391a2fde459c9: $$M_2:\quad
p(H\mid\theta,M_2)=\theta^2,
\qquad
p(T\mid\theta,M_2)=1-\theta^2$$

fff02acb76a476ce7bfa3e210915c8fe527188d0: $$\theta=0.75$$

db02acebb2363b045857b1939b2b7eb8d6e4d7df: $$\binom{20}{15}(0.75)^{H}(0.25)^T$$

78f4b52857e6745eb1bdc792d903b4be3ab04099: $$M_1$$

a00fb3b9789873bcf03043d922da7abf09c62d39: $$\binom{20}{15}(0.75^2)^{H}(1-0.75^2)^T$$

8058b65f1c8bc52c2087cdbe232a69297353b831: $$M_2$$

ee6be83d1a13b423061d3c0eebcdca1043c922b4: $$p(\mathcal D\mid\theta=0.75,M_1)
\neq
p(\mathcal D\mid\theta=0.75,M_2)$$

40ac270441c63b13a8615ac385cc3a4c981f4bf7: $$\hat{\theta}_1$$

474d4d46eef248711b2ad0bc604490596a88eac6: $$\hat{\theta}_2$$

%%
## Drawing
```compressed-json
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
```
%%