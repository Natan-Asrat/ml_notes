---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
Stochastic Gradient Method ^HUY6qZxw

In machine learning, we often do not need to compute the gradient using the entire dataset at every iteration. ^9yB0pdJv

we can use a randomly selected training example or minibatch to obtain a cheaper, noisy estimate of the gradient. ^Wpzus4Xo

Stochastic optimization: the goal is to minimize the average value of a function: ^4rVxE6JT

where     is a random input to the objective ^iPb20GvX

it could be a training example drawn randomly from the training set ^ZnBHYqXM

Before, we often wrote simply ^mbFFJbw7

For a dataset, this might actually mean the average loss over all training examples: ^j9F4NXS0

If the stochastic gradient estimate is unbiased and if we repeatedly sample z, the average of those gradients approach the true gradient ^PAZadYxX

since q(z) is independent of the parameters, we can write: ^4mFuvIom

For one data point: we choose one example ^SALN52Xl

this is the strict/classical example of stochastic gradient descent ^slY7IDpt

For a minibatch, choose a a small batch ^TSyBKaJH

this is minibatch SGD ^SdYOISYW

Choosing the Step Size ^YRKhqQj4

Option 1:  ^eJ40spoe

start with a small learning rate and gradually increase it, evaluating performance using a small number of minibatches ^KcvsdaW4

then make a plot and pick the learning rate with the lowest loss
(or a slightly smaller rate) ^AxmrkRlZ

Option 2: ^Uw1O9tyL

instead of a single constant constant learning rate, use a learning rate schedule ^7XtSGozw

to achieve convergence, the schedule should satisfy the Robbins-Monro conditions ^paVdsE67

Examples: ^cZ14D1sK

piecewise constant  ^M18tw2sE

   are a set of time points at which we adjust the learning rate to a specified value ^UWP2eBZR

- we may set              to reduce the initial learning rate by a factor of
for each milestone or threshold we pass.... a.k.a step decay ^2HnAS3BN

- reduce-on-plateau: calculate threshold adaptively, estimating when the train or validation loss has plateaued ^QbevwNDa

exponential decay ^daz4Sk2p

typically too fast ^AvCv09cO

polynomial decay ^MWxXZ2rg

commonly choose             and ^0yR85pJH

corresponds to a square root schedule: ^SBcSl0IQ

learning rate warmup (one-cycle learning rate schedule): ^HmJinOVq

quickly increase the learning rate and then gradually decrease it again ^5adGvjNn

cyclical learning rate: ^NhsLWyuP

increase and decrease the learning rate multiple times, in a cyclical fashion ^EIueXOch

to escape local minima ^tyJAMX52

Option 3: use line search ^GTIpxPGx

tricky to use with SGD ^21aAeuhp

can be made to work if the variance of the gradient noise goes to zero over time ^c5MAQueA

noisy gradients make the computation of the Armijo condition difficult ^6q9jsKA8

Iterative Averaging ^StOdWmP9

parameter estimates produced by SGD can be very unstable over time ^4VLLgXH8

to reduce the variance of the estimate, compute the average using: ^iEzsioIf

Iterative Averaging (Polyak-Ruppert Averaging): ^7wXsCa62

In the case of linear regression, this method is equivalent to     regularization (i.e., ridge regression). ^rmABt7gV

Standard Exponential Averaging gives more weight to recent parameters: ^edyhlBrj

Older ones receive exponentially smaller weights: ^H9tENO7f

Polyak–Ruppert uses an equal average of the iterates: ^yWLAGIz5

every included iterate gets the same weight ^1j4ScS6N

Stochastic Weight Averaging also uses an equal average: ^lapGbiDQ

are the selected snapshot times ^D5GODb63

looks very similar to Polyak–Ruppert averaging ^aKHWahfY

difference is how the learning-rate schedule generates the iterates that are averaged ^EaStzgCV

The iterates could correspond to every epoch, every few epochs, or specific checkpoints determined by the SWA schedule. ^5sGa0sjp

i.e. suppose you've already trained the network and reached the good-loss region. Then you switch to the SWA phase. If you collect one parameter vector per epoch: ^0guO9NZI

Variance Reduction ^rFS77XD9

reduce the variance of the gradients, rather than the parameters themselves ^EjVJLSiD

Stochastic variance reduced gradient (SVRG): ^nTZRBTxQ

With ordinary SGD, we use one example or minibatch to estimate the gradient: ^XLkooxa5

Suppose the true gradient is ^ojlpLGmN

but a randomly selected example gives:  ^6RW8Ile6

can therefore point in a somewhat wrong direction ^oEjkGAXb

Every so often, say once per epoch, SVRG chooses a snapshot: ^JEVupmDJ

computes the full gradient there: ^rb73x8Cz

is a relatively accurate baseline for what the overall gradient looks like ^A6uUF5BD

Then at     , randomly select a training example ^JOYw3nb6

Instead of computing only ^eJgR0c2l

SVRG computes two gradients using the same example: ^AVisk4uo

Current Location: ^l6iUSOWB

Snapshot location: ^V54e8TxU

If the randomly selected example gives a noisy gradient at the current point: ^JKa98eOp

The corresponding gradient at the snapshot often contains similar noise: ^zvnZTRdS

When we subtract them,                         some of that shared noise cancels. ^aq30ZSEn

(might be noisy because that particular example behaves unusually) ^bM1lpbuo

We add back the accurate full gradient: ^OorJZK6Y

allowing the difference                         to account for how the gradient changes between the snapshot    and the current parameters ^otcGO18i

Stochastic averaged gradient accelerated (SAGA): ^mrqp5bu7

only requires one full batch gradient computation, at the start of the algorithm ^o1T1z3i5

At the beginning, SAGA computes the gradient for every example at the initial parameters: ^4AgT23eQ

Then it computes their average: ^M6qGoXh6

This is actually the full gradient at ^F1oBm25o

Because every example has been evaluated at ^T1OmMBhx

At iteration t, SAGA randomly chooses one example and computes the gradient of that example at the current parameters:  ^l9pVVfGI

The SAGA gradient estimate is: ^RRRJ4nCg

Example: ^hYDyXha2

selected example n=5 ^RImkeJJz

old stored gradient: ^6SwezzQd

calculate a newer gradient: ^MaMT3NaC

The difference                       tells us how the gradient for example 5 has changed since the last time we evaluated it ^RrP03xWP

add this change to the stored average: ^283ElahP

After using example n, we replace its old stored gradient: ^4tglKZjI

the table of stored gradients gradually gets updated ^ixOiuBJ5

when one gradient changes, we don't need to recompute the entire sum ^Gtc2k7my

simply remove the old contribution and add the new contribution ^kusN20Ct

which is the corrected estimate of the full gradient. ^YVnnqVlE

(not     ) ^yfcMOkeL

techniques such as batch normalization, data augmentation, and dropout introduce additional randomness, so the loss can vary even when the parameters and data index remain unchanged. ^j6jMofB0

There are difficulties in applying variance-reduction methods to conventional deep-learning ^14rK6ZfK

Variance-reduction methods such as SVRG and SAGA rely on the loss for a given example being determined by the model parameters and the example itself. ^xYptPaFo

Preconditioned SGD ^lDwSlLyi

We want different parameters to use different effective learning rates. ^7idAmof3

Instead of ^UoXrhPss

we use: ^QAKVrOxl

where       is a preconditioning matrix (the preconditioner) chosen to be positive definite ^vMMHXdGf

the noise in the gradient estimates make it difficult to reliably estimate the Hessian, which makes it difficult to use second order methods ^hysxXSWP

it is also expensive to solve for the update direction with a full preconditioning matrix ^jFpQDRN5

so, most practitioners use a diagonal preconditioner ^4DjUup0i

Imagine  ^eOLvEbba

Vanilla SGD treats both coordinates using the same learning rate: ^FAHnCuAC

A preconditioner can instead scale them differently: ^lFbqHENe

then: ^Nl0pPMe9

A full matrix could account for relationships between parameters ^hgpGeJlW

AdaGrad: ^sml77Di8

short for adaptive gradient ^dQZzUtgR

The update has the following form: ^EJWX5veW

where ^25A7t4D8

indexes the dimensions of the parameter vector ^NNfPAd3e

is the sum of the squared gradients ^PFVqILGH

is a small term to avoid dividing by zero ^FUVxwXDz

this is equivalent to taking ^vgfcIoo3

AdaGrad keeps track of how large the gradient has been for each parameter ^C06MrTAt

Suppose: ^rxi2ViMI

AdaGrad keeps a separate accumulated squared-gradient value for each parameter: ^xahJFQ7r

there are D number of such values: ^KfA9JBWZ

Example with three parameters: ^xOyPOZnl

The update is: ^pDgvZpak

Suppose parameter 1 has accumulated large squared gradients: ^06bZzH2O

parameter 2 has accumulated small squared gradients: ^ssONrQ10

Then their current gradients are scaled differently: ^U6VvEUfp

this effectively gives parameter 1 a smaller learning rate and parameter 2 a larger learning rate ^pjHRtF6G

AdaGrad's effective learning rates can eventually become too small as       keeps getting larger and larger. ^cWx0IepL

Problem: ^YevkneHQ

RMSProp: ^v7TAed90

prevents the accumulated squared gradients from growing indefinitely ^XA7q4E0v

Instead of remembering all past squared gradients equally, it uses an exponentially weighted moving average. ^0aSVfojC

recent squared gradients have more influence, while the influence of older gradients gradually decays ^dy1bhVgH

thus, the RMSProp accumulator does not have to keep increasing over time ^lxWid0fL

The parameter update has the same elementwise form in RMSProp: ^ygu8h0wB

The difference is how       is computed: ^BmvKo7zC

we usually use ^TrLaVOWw

AdaDelta: ^t98ac1aa

independently introduced, and is similar to RMSProp ^o6ixPWZj

it also keeps an EWMA of the updates ^U9mBOg0y

is the same as in RMSProp ^IrlvNJ5N

or ^2fMkGJcG

where: ^tRinYNoo

This eliminates the need to tune the learning rate ^tH9LfAzP

which means one can simply set ^WpybUkLd

Example: ^JkBr6VuR

Suppose the optimizer has been moving through a region where the gradients are consistently large: ^ODKii99a

in AdaDelta, large gradients contributed to relatively large parameter updates in previous iterations ^H9CS2GLd

will also be relatively large ^MbMxVrOg

suppose the current gradient is large as well ^NsnSIzbq

The denominator tries to reduce the update ^LPQpSUJ9

But the numerator remembers that large updates have historically been appropriate in this region ^gdnZnYGC

Suppose the optimizer has been making only small parameter updates in recent iterations. ^iRlrIWAm

then the numerator will be small and provides little compensation
when the denominator tries to reduce the update ^O7xgLtV7

The update for AdaDelta (3 parameters): ^pGGtmaj0

Adam: ^BtyN6wqu

combine RMSProp with momentum, by computing an EWMA of the gradients (as in momentum) and squared gradients (as in RMSProp) ^zKvrZK2G

perform the following update: ^22zKl0YI

stands for “adaptive moment estimation” ^DyMkI6Yj

standard values for the various constants are ^MtvUyAp1

setting            and no bias-correction recovers RMSProp ^52Sla49T

If we initialize with ^ArQppV6q

initial estimates will be biased towards small values ^qK9pjldm

using the bias-corrected moments: ^PUL8X2UE

the bias corrected update: ^MhaLyvwz

At t = 1: ^CMaOEsTp

The update for Adam with 3 parameters: ^iroqME4R

Issues with adaptive learning rates: ^Q5BgTytE

the overall learning rate is determined by ^pFgyeu14

which changes with time ^dSeGoO4B

their learning rate adaptation can result in non-convergence even on convex problems ^tLksr7ZG

since the EWMA methods are typically used in the stochastic setting where the gradient estimates are noisy ^NHCPeNGy

Vanilla Adam can be made to converge by carefully tuning      and      for each dataset ^jpQBgDg8

More robust variants that modify Adam:
    - AMSGrad
    - Padam
    - Yogi
    - ADOPT (provides provable convergence under its theoretical assumptions) ^bCMbK5Db

Non-diagonal preconditioning matrices ^DMT0Gu2K

Full-matrix AdaGrad: ^1aCxI5fj

where ^IVYsT7Nk

Example: ^DSDsig37

For the three-parameter case, suppose at each iteration your gradient has three components: ^6hszxXUM

construct     by putting the gradient vector from each iteration as a column ^kKVHJxa8

the inner product measures how the gradients of two parameters behave together across iterations ^cHbXAOoh

Each entry is ^wvWRxatW

tells us whether the gradients associated with the two parameters tend to have the same or opposite signs across iterations. ^d8m3MrO3

Large positive value: the two parameter gradients often have the same sign 
→ the two parameters tend to be pushed in related directions. ^hAMnW3e6

Large negative value: the two parameter gradients often have opposite signs 
→ the two parameters tend to be pushed in opposing directions. ^QnquxN3y

Near zero: there is little consistent relationship between the directions of the two parameter gradients. ^4N1aPcFQ

just as AdaGrad adds    for numerical stability, the full-matrix version adds ^Q0KcNOuO

There is no need to store the entire gradient history: ^jHZCSdjM

maintain the accumulated matrix directly: ^uzWC8tQK

for a new gradient: ^sKOGgq2x

is an outer product ^ZNTLnAv1

The Shampoo algorithm ^IRCldSDE

essentially a way to get some of the benefits of full-matrix preconditioning without constructing one enormous matrix for the entire model. ^EuPl2f5T

Neural-network parameters aren't naturally just one giant vector. ^rRyy5ZyZ

They're organized into matrices and tensors. ^4zyXx4AR

suppose one layer has ^6Avo8ik3

There are only 12 parameters ^Ja0CYKGx

If we flatten them: ^opGSt6tW

Then full-matrix AdaGrad would want a 12 x 12 preconditioner ^WIJqRS3E

The gradient has the same shape as ^1is00ZpZ

Each entry tells us how the loss changes with respect to that particular weight ^2TZfrPQj

Shampoo asks:  ^g3L49tz7

1. How are the rows of the gradient behaving?  ^o4NcNeaG

Calculate ^mvfkh1F7

Dimensions: (3x4)(4x3) = 3x3 ^RDBR5RmS

Define: ^hK7i50Pt

2. How are the columns of the gradient behaving? ^JihaSVXG

Calculate ^zyzjzKdu

Dimensions: (4x3)(3x4) = 4x4 ^8mQjz9PG

Define: ^BRTHgMpE

Now we have a 3x3 and a 4x4 matrix instead of a 12x12 ^17doSmSS

i.e. ^SraCMz1W

each row: ^8Ez4G8Kj

So each entry compares two rows: ^PPVgi7xZ

for example: ^BS6FnQ0i

is the dot product between row 1 and row 2 ^0cTinS2f

The update becomes: ^iR4tO2oT

## Embedded Files
b111f3a3d4d30a6f8b6b252ede238a2debc53154: $$\mathcal{L}(\theta) = \mathbb{E}_{q(z)}\left[ \mathcal{L}(\theta, z) \right]$$

3dfbab58adb77d89b2491ddc2b5ca1bdb172cc97: $$z$$

73e1f22341e5b5d77c614556cb213af723aa8afe: $$\mathcal{L}(\theta)$$

1577074b4eb4b3f87eb4933654c8c2948c519bb0: $$\mathcal{L}(\theta) = \frac{1}{N} \sum_{i=1}^N \mathcal{L}(\theta, z_i)$$

b2a2dfa1a7d5226b75cf1b61e885d47856cd9f49: $$\nabla_\theta \mathbb{E}_{q(z)}\left[ \mathcal{L}(\theta, z) \right] = \mathbb{E}_{q(z)} \left[ \nabla_\theta \mathcal{L}(\theta, z) \right]$$

6ea981d2ba1fa37727b0aaf81c255d6b107752f2: $$z_t$$

7fefffc0704988e11922559b0d1a6440d1321a1e: $$g_t= \nabla_\theta \mathcal{L}(\theta_t, z_t)$$

10c8b06bc5cc6b0bc0c1e23790ee39673ea5dab4: $$B_t$$

407f38ef91d44bffa1de22ca62eb9e6bb90cbb89: $$g_t = \frac{1}{\lvert B_t \rvert} \sum_{i \in B_t} \nabla_\theta \mathcal{L}(\theta_t, z_i)$$

8f3933c2f1bd2f03b6d9349acadca86937837bea: $$\eta_t \rightarrow 0 , \frac{
\sum_{t=1}^\infty \eta_t^2
}{
\sum_{t=1}^\infty \eta_t
} \rightarrow 0$$

40dc24f98f4fb33b9806b26ab2270b48d2262294: $$\eta_t = \eta_i \ \text{if} \ t_i \le t \le t_{i+1}$$

686c762aa1a30998b1d0a724a765b837afaef9c6: $$t_i$$

0dc5675d43e72d91e885ba2247395eb2fa4d0e64: $$\eta_i = \eta_0 \gamma^i$$

096ccf456fb9e56a8678514067bb104a24e51307: $$\gamma$$

93eb7b82b66d17fd04095ee3bc10c6ba7eb5ac7c: $$\eta_t = \eta_0 \exp(-\lambda t)$$

7701d5f2a8d348bba98806da57b1c92502d86449: $$\eta_t = \eta_0 (\beta t + 1)^{- \alpha}$$

919434a7f35ad8d47c77d7b64d8b2b08a7a6fafd: $$\alpha = 0.5$$

8a061cf43ea4a0193da06606cd9c525d1f7f1696: $$\beta = 1$$

c632c0e84f643ad90ca39c60d038036168e9bb99: $$\eta_t = \eta_0 \frac{1}{\sqrt{t+1}}$$

46253d8a658f3048f18c82710267d73b12612ce5: $$\bar{\theta}_t = \frac{1}{t} \sum_{i=1}^t \theta_i = \frac{1}{t} \theta_t + \frac{t-1}{t} \bar{\theta}_{t-1}$$

a7453eabf4762da9dcb5f67790612bfa4c7ca11f: $$\ell_2$$

83b96232f2cd23e41ea8ff7374a8d63d8bd137dd: $$\bar{\theta}_t = \beta (\bar{\theta}_{t-1}) + (1-\beta)\theta_t$$

aefbab43288c6b8982dbe9ac8beccd54fcdfa7d2: $$0 \le \beta < 1$$

26f22e3e60209b20530e9a27c061d0b4e66a11ec: $$\bar{\theta}_t = (1 - \beta)\theta_t  + (1 - \beta)\beta \theta_{t-1} + (1 - \beta)\beta^2 \theta_{t-2} + \cdots$$

940880d6c4d1b3b1bac636b766f4875771d4e090: $$\bar{\theta}_t = \frac{1}{t} \sum_{i=1}^t \theta_i$$

032a4776c165f39141a95cb0c08c06282ccdb1cb: $$\theta_{\text{SWA}} = \frac{1}{K} \sum_{k=1}^K \theta_{t_k}$$

9e8202c061ba29f1e294872bd39906e91f9316cb: $$t_1, \dots, t_K$$

917089f34d79af3c4a031319323e987498bd3461: $$\theta_{t_1}, \theta_{t_2}, \theta_{t_3}, \theta_{t_4}$$

efe7628e36413e765a5c200a8d2deee96330a4f5: $$\theta_{\text{SWA}} = \frac{1}{4} \left(\theta_{t_1}+ \theta_{t_2}+ \theta_{t_3} + \theta_{t_4}\right)$$

a89b93b00249178fe53513271cf174dfd73b8f4c: $$g_t = \nabla_\theta \mathcal{L}(\theta_t,z_t)
]$$

fbc904d2b5526664d9170a36368a6c4bc8a1b1b1: $$\nabla \mathcal{L}(\theta_t) = \begin{bmatrix}
2 \\
1
\end{bmatrix}$$

36231b5551aec2bddab9bb65d3da65dad485b61d: $$g_t = \begin{bmatrix}
5 \\
-1
\end{bmatrix}$$

020684a4fc8b3d6a13905066c0e66c042c018369: $$\tilde{\theta}$$

ddd0b4ca47b9a5a174f3a908450698f7d0122055: $$\tilde{g} = \nabla \mathcal{L} (\tilde{\theta})$$

1e533f6b04dba74d94beedae9919d0b1ff5074cc: $$\tilde{g}$$

70e8bc4844a0e16cebc5261ca9993e581df2b3dc: $$\theta_t$$

2438709580633fb563ddf07790421ff4f6d1bfac: $$z_t$$

5da2636128c743dfda2798f81d10a9089112ab69: $$\nabla \mathcal{L}(\theta_t, z_t)$$

7f4e5f189fd93d0ff02b2f34294e6e477858764e: $$\nabla \mathcal{L}(\theta_t, z_t)$$

834ca6387bf519eddc423e71442ebece6fbee199: $$\nabla \mathcal{L}(\tilde{\theta}, z_t)$$

9dbe86848ed5e02ed0cff625764d5fa9b2aee461: $$g_t = \nabla \mathcal{L}(\theta_t, z_t) - \nabla \mathcal{L}(\tilde{\theta}, z_t) + \nabla \mathcal{L}(\tilde{\theta})$$

fd310b913dcbb821910181d55009ba46353e4cc5: $$\nabla \mathcal{L}(\theta_t, z_t)$$

23fd3235b326cebbb8e17e4249f35053666d5489: $$\nabla \mathcal{L}(\tilde{\theta}, z_t)$$

e942ce0c8f3058e1b3d5d0adb8c2d1ab375b8152: $$\nabla \mathcal{L}_t(\theta_t) - \nabla \mathcal{L}_t(\tilde{\theta})$$

37e942eba69a3c5f41f911a5bec085dc4342281f: $$\nabla \mathcal{L}_t(\theta_t) - \nabla \mathcal{L}_t(\tilde{\theta})$$

3289f4a670be353c803569fbed5d2b1a2bee5798: $$\tilde{\theta}$$

dfaf8030d906a36a931293d122f02e49dea6cf68: $$\theta_t$$

e331ec8502a8baecc817c5bb89c6d6f82d10e7f6: $$\nabla \mathcal{L}(\tilde{\theta})$$

97f82e6cb6bd56b0355201544999c0f2ca7769f7: $$g_n^\text{local} = \nabla \mathcal{L}_n (\theta_0)$$

252a8eb5ee87cc7e11746c2c0e4ecb7afe3248e9: $$g^\text{avg} = \frac{1}{N} \sum_{n=1}^N g_n^{\text{local}}$$

3ea2794b802732397ce5b951bb78b5b2ea58ffa1: $$\theta_0$$

876a42ba318639afc27e1e9d22b859f7d2369293: $$g^\text{avg} = \nabla \mathcal{L}(\theta_0)$$

21b596ae857657a4c46ea18f800f624302eee1fb: $$\theta_0$$

f3401c7cd7258c4da8b21888b3ef7ec3612b2bf0: $$n \sim \operatorname{Unif}\{ 1, \dots, N \}$$

88f7bad23aa411c8e14662e9ff24eabaa694be3e: $$g_t = \nabla \mathcal{L}_n (\theta_t) - g_n^\text{local} + g^\text{avg}$$

a82e45f6796676da2913fe920a37f3cc5a7103d8: $$\nabla \mathcal{L}_n (\theta_t)$$

3166bda0548a8a7b4a87f65d873eec3e0491eade: $$g_5^\text{local} = \nabla \mathcal{L}_5 (\theta_0)$$

e062cc64a7d3ed253253c64c925d9de276b039da: $$\nabla \mathcal{L}_5 (\theta_t)$$

40e81b0883c1d59eeb7524360a1dd1e7bb8aefcf: $$\nabla \mathcal{L}_5 (\theta_t) - g_5^\text{local}$$

f790863d9cd9ce99d6ad2d82a66f37ce082999f4: $$g^\text{avg} + \left[ \nabla \mathcal{L}_n (\theta_t) - g_n^\text{local} \right]$$

668552d87a599abed2851fb56f8b9ec9d888115e: $$g_n^\text{local} \leftarrow \nabla \mathcal{L}_n (\theta_t)$$

ad3884acb2641e70dfaabc87f2e8ed5c08851f72: $$g_\text{new}^\text{avg} = g_\text{old}^\text{avg} + \frac{1}{N} (g_\text{n}^\text{new} - g_\text{n}^\text{old})$$

3207475ad89fcfb15153ce7574a7b5117f62e551: $$g_t$$

c3b2ece9002692e1c047c406690f436f31e7ee4f: $$\theta_{t+1} = \theta_t - \eta_t \mathbf{M}_t^{-1}g_t$$

07f28cbcaa757f601ada42719edebcfccbeba3d5: $$\theta_{t+1} = \theta_t - \eta_t g_t$$

3bedf06ef9afe62d5633ba9d456ba54cfd2117c5: $$\mathbf{M}_t$$

6517c1789f5f4fb8a0561d36ce0c2aa096c44db5: $$g_t = \begin{bmatrix} 10 \\ 1 \end{bmatrix}$$

1fa2ed4268af9bcf380d7ae9cd7f265ce962dad6: $$-\eta_t g_t = - \eta_t \begin{bmatrix} 10 \\ 1 \end{bmatrix}$$

f67aa71d592bc0f0500c49366912a493aa44c1bd: $$\mathbf{M}_t^{-1} = \begin{bmatrix}
0.1 & 0 \\ 0 & 1
\end{bmatrix}$$

99cc9878fb2d4d50e66103d21429f5d94fbbe352: $$-\eta_t \mathbf{M}_t^{-1} g_t = - \eta_t \begin{bmatrix} 1 \\ 1 \end{bmatrix}$$

019f95dbc7632dd8565c935ed5da61802bc86a86: $$\mathbf{M}_t^{-1} = \begin{bmatrix}
a & b \\ c & d
 \end{bmatrix}$$

4efa52ba9a5b19bce92cddd5dd6744a37775da7f: $$\theta_{t+1, d} = \theta_{t, d} - \eta_t \frac{1}{\sqrt{s_{t,d} + \epsilon}} g_{t,d}$$

6c73dcd11d1938fd3f26c44aaa7b2d94e8709e98: $$d = 1:D$$

1a2e20ce0f1c2ca07a03b59e953aa43d062e2ca8: $$s_{t,d} = \sum_{i=1}^t g_{i,d}^2$$

ff32e228c886e94e6a1ff0eed24549b686e14d8a: $$\epsilon > 0$$

8e300c10a8f704ab64ae813f7c3efc4030ed80d7: $$\mathbf{M}_t = \operatorname{diag}(s_t + \epsilon)^{1/2}$$

dc2e4b9adbce2e87b4cb8efff4a4f02f93f3903e: $$\theta_t = \begin{bmatrix}
\theta_{t,1} \\
\theta_{t,2} \\
\vdots \\
\theta_{t,D} \\
\end{bmatrix}, \quad g_t = \begin{bmatrix}
g_{t,1} \\
g_{t,2} \\
\vdots \\
g_{t,D} \\
\end{bmatrix}$$

08ea4d89177e97321beae3f230f7471f7ac75531: $$s_t = \begin{bmatrix}
s_{t,1} \\
s_{t,2} \\
\vdots \\
s_{t,D} \\
\end{bmatrix}$$

7dcf787b25686a401e2f720b70deedbba0a4c109: $$s_{t,d} = \sum_{i=1}^t g_{i,d}^2$$

a612b12deed20b2b5a4ed773777bd4b36606bf56: $$\theta_t = \begin{bmatrix}
\theta_{t,1} \\
\theta_{t,2} \\
\theta_{t,3} \\
\end{bmatrix}, \quad s_t = \begin{bmatrix}
s_{t,1} \\
s_{t,2} \\
s_{t,3} \\
\end{bmatrix}$$

f11b1bd2103e26b75732a1dec290ebc98e4a0506: $$\theta_{t+1} = \theta_{t} - \eta_t \begin{bmatrix}
\frac{g_{t,1}}{\sqrt{s_{t,1} + \epsilon}} \\
\frac{g_{t,2}}{\sqrt{s_{t,2} + \epsilon}} \\
\frac{g_{t,3}}{\sqrt{s_{t,3} + \epsilon}}

\end{bmatrix}$$

bab642682f4070d94ec903a2d4b1cbeff48ee228: $$s_{t,1} = 100$$

5feba55a263b7c978cb372df3cf930da21dd1c29: $$s_{t,2} = 1$$

956b989f2fe326d5c2d8bd0e113b56cb10a5ee22: $$\frac{g_{t,1}}{\sqrt{100}} = \frac{g_{t,1}}{10} , \qquad \frac{g_{t,2}}{\sqrt{1}} = g_{t,2}$$

df4f7217fa5b94cb3d8e4c160df10e770e4ca5ca: $$s_{t,d}$$

b2217e7e012913971fd72a4237f3a68e86bc14d0: $$\theta_{t+1} = \theta_{t} - \eta_t \begin{bmatrix}
\frac{g_{t,1}}{\sqrt{s_{t,1} + \epsilon}} \\
\frac{g_{t,2}}{\sqrt{s_{t,2} + \epsilon}} \\
\frac{g_{t,3}}{\sqrt{s_{t,3} + \epsilon}}

\end{bmatrix}$$

81e9bbd179e7d2099b4197e99ccb4f0d9c6533aa: $$s_{t+1,d} = \beta s_{t,d} + (1-\beta) g_{t,d}^2$$

694c9384051c95891559b76790845cba60f4e62c: $$s_{t, d}$$

099d2bdc2b320ea1c2a1ffa0da6d2439d8301934: $$\beta = 0.9$$

699d19a5c65a17feb24a4f58cd230ec40bd85d6b: $$\delta_t$$

8cc8385cf8ee23f22d034e22008af54b38e9d182: $$\theta_{t+1, d} = \theta_{t, d} - \eta_t \frac{\sqrt{\delta_{t, d} + \epsilon}}{\sqrt{s_{t,d} + \epsilon}} g_{t,d}$$

6b6360356cb6dfc512368b4920559a0a0b50a625: $$\Delta \theta = - \eta_t \frac{\sqrt{\delta_{t, d} + \epsilon}}{\sqrt{s_{t,d} + \epsilon}} g_{t,d}$$

9606b239aab2bd80179859f914e7c6c6599b2a55: $$\delta_t = \beta \delta_{t-1} + (1-\beta) (\Delta \theta_t)^2$$

1ed05c4892204da5dccbadfa6cc3b2571b0e8eb2: $$s_t$$

506a21d12c31b012b2fd054b0fcfdfaad3cf9b57: $$\eta_t$$

ddd3a10833d755cb1877c741a3427aa99873b892: $$\eta_t = 1$$

9863aaf0e47242245dd5bce5a991dc770f20ef79: $$\delta_{t-1}$$

da173e16cd27866fa6e75627779e54080e1dd5e0: $$\theta_{t+1} = \theta_{t} - \eta_t \begin{bmatrix}
\frac{\sqrt{\delta_{t-1, 1} + \epsilon}}{\sqrt{s_{t,1} + \epsilon}} g_{t,1} \\[6pt]
\frac{\sqrt{\delta_{t-1, 2} + \epsilon}}{\sqrt{s_{t,2} + \epsilon}} g_{t,2} \\[6pt]
\frac{\sqrt{\delta_{t-1, 3} + \epsilon}}{\sqrt{s_{t,3} + \epsilon}} g_{t,3}

\end{bmatrix}$$

5fcbc4b1248d76a1fd93db87b271625464aa7274: $$\begin{align*}
m_t &= \beta_1 m_{t-1} + (1-\beta_1)g_t \\
s_t &= \beta_2 s_{t-1} + (1-\beta_2)g_t^2
\end{align*}$$

c05a119b3c596b6b15b9b44db25806760a16878c: $$\theta_{t+1} = \theta_t - \eta_t \frac{m_t}{\sqrt{s_t} + \epsilon}$$

4b8fe7023eab00cdba72307f85878677ea18afdd: $$\beta_1 = 0.9,\quad \beta_2 = 0.999, \quad \eta_t = 0.001, \quad \epsilon = 10^{-6}$$

1be8c94c1f82a3ac9d014478150ef963525cc30f: $$\beta_1 = 0$$

4493dd22233dd04dbe18ad0a7e46f1be361afb22: $$m_0 = 0, \quad s_0 = 0$$

0244284adbcd946c7cb1fb7c410d31c3c648a125: $$\begin{align*}
\hat{m}_t & = m_t / (1 -\beta_1^t) \\
\hat{s}_t & = s_t / (1 - \beta_2^t)
\end{align*}$$

632d00f91150fba44e04806aac802bd2ea87a96b: $$\theta_{t+1} = \theta_t -\eta_t
\frac{\hat m_t}{\sqrt{\hat s_t}+\epsilon}$$

18f4b23251c9ae4712d1d7a7ee629e30675e8d67: $$m_1 = (1 - \beta_1) g_1$$

65eab7a8233de3ea685f3ffac9c9948f07131635: $$\theta_{t+1} = \theta_{t} - \eta_t \begin{bmatrix}
\frac{\hat{m}_{t,1}}{\sqrt{\hat{s}_{t,1}} + \epsilon}  \\[6pt]
\frac{\hat{m}_{t,2}}{\sqrt{\hat{s}_{t,2}} + \epsilon} \\[6pt]
\frac{\hat{m}_{t,3}}{\sqrt{\hat{s}_{t,3}} + \epsilon}

\end{bmatrix}$$

285d2b8189a00beab8692d0d88a1a9811bf45381: $$\eta_0 \mathbf{M}_t^{-1}$$

c508090a94cdff12373f3527bdde3579565795a2: $$\beta_1, \qquad \beta_2$$

0286354fb3fc97d6a63f01b015e97f0260741187: $$\mathbf{M}_t^{-1} = \left[ (\mathbf{G}_t\mathbf{G}_t^\top)^{1/2} + \epsilon \mathbf{I}_D \right]^{-1}$$

6926005b75ef894928424b93b269b4131619212c: $$\mathbf{G}_t = [g_t, \dots, g_1]$$

1f27cdf42b82137e912ffd83c68240ed85b0ae3f: $$g_t = \begin{bmatrix}
g_{t,1} \\
g_{t,2} \\
g_{t,3} \\
\end{bmatrix}$$

a0d68b43acc1a25f83ea15c4e875657e984f8c2d: $$\mathbf{G}_t$$

a186b1b779dbae855829138330b4f8892f0699e7: $$g_1 = \begin{bmatrix}
g_{1,1} \\
g_{1,2} \\
g_{1,3} \\
\end{bmatrix}, \quad g_2 = \begin{bmatrix}
g_{2,1} \\
g_{2,2} \\
g_{2,3} \\
\end{bmatrix}, \quad g_3 = \begin{bmatrix}
g_{3,1} \\
g_{3,2} \\
g_{3,3} \\ \end{bmatrix}$$

15a0bffcafd7ab028e845270b94feef92ccc9ea9: $$\mathbf{G}_3 = [g_3, g_2, g_1]  = \begin{bmatrix}
g_{3,1} & g_{2,1} & g_{1,1} \\
g_{3,2} & g_{2,2} & g_{1,2} \\
g_{3,3} & g_{2,3} & g_{1,3} \\

\end{bmatrix}$$

58b4a760e6275fee4819a5c455ff1239d94e085f: $$\mathbf{G}_t\mathbf{G}_t^\top$$

1ba198b1efcb4ce92f85d9b4ff70c943f6ad4b32: $$(\mathbf{G}_t\mathbf{G}_t^\top)_{i,j} = \sum_{\tau=1}^t g_{\tau, i} g_{\tau, j}$$

682a7a6da5e62fb68681dcdcdf40228d9d718d7b: $$\epsilon$$

cfd959a31d5f6fec235869ab31843fea0aefee59: $$\epsilon\mathbf{I}_D$$

ecd32af9482ef728245949784de36388fbfa0746: $$\mathbf{A}_t = \mathbf{G}_t \mathbf{G}_t^\top$$

cd681698f0577f23570bf91ee8216b2240cafe69: $$\mathbf{A}_t = \mathbf{A}_{t-1} + g_t g_t^\top$$

6951800e3cd7891e26a2ede41f717e378af27aca: $$g_t g_t^\top$$

fef1623c12ead5c5cfb08e15733dbf6a84d70d22: $$W \in \mathbb{R}^{3\times 4}$$

df3c8fe48d164d697be9afed32611bce5262c53b: $$W \longrightarrow \theta \in \mathbb{R}^{12}$$

5a4d8fec9380a46e306249c1bb5c43eae8d4217c: $$W$$

dacaabcbf203f602c40b8419790f3cdcc2d20515: $$\mathcal{G}_t \in \mathbb{R}^{3 \times 4}$$

f294edc743d813cb54a7288162403b3e25188728: $$\mathcal{G}_t = \nabla_W \mathcal{L}(W_t)$$

8c3f95e9362742b102eb5aa19d9c5c87d485ad53: $$\mathcal{G}_t \mathcal{G}_t^\top$$

cff278db3e629ca02104118a11ba95996f949359: $$L_t = L_{t-1}  - \mathcal{G}_t \mathcal{G}_t^\top$$

01e2a804986dfada2d7598c664c534192fa431ec: $$\mathcal{G}_t^\top\mathcal{G}_t$$

5437a090eb6a09a7eb2c57798160c12d62b5d567: $$R_t = R_{t-1}  - \mathcal{G}_t^\top\mathcal{G}_t$$

65f6a6f3679918a30c105e2168d3539b4e5e2482: $$L_t \in \mathbb{R}^{3 \times3}$$

2331b42ba7fdfec20bbe75e687e0e15a07eebd35: $$R_t \in \mathbb{R}^{4 \times 4}$$

8a7c113f707b106d507cc352ff859d85373b82d4: $$\mathcal{G}_t=
\begin{bmatrix}
g_{11}&g_{12}&g_{13}&g_{14}\\
g_{21}&g_{22}&g_{23}&g_{24}\\
g_{31}&g_{32}&g_{33}&g_{34}
\end{bmatrix}$$

8801af592577b0eaedc0ffa029ba5016895f50bf: $$\begin{align*}
r_1=
\begin{bmatrix}
g_{11}&g_{12}&g_{13}&g_{14}
\end{bmatrix}\\[6pt]

r_2=
\begin{bmatrix}
g_{21}&g_{22}&g_{23}&g_{24}
\end{bmatrix}\\[6pt]

r_3=
\begin{bmatrix}
g_{31}&g_{32}&g_{33}&g_{34}
\end{bmatrix}
\end{align*}$$

a5e4c255325988d0c358925617ef158491a1f7c4: $$\mathcal{G}_t \mathcal{G}_t^\top =
\begin{bmatrix}
r_1r_1^\top&r_1r_2^\top&r_1r_3^\top\\
r_2r_1^\top&r_2r_2^\top&r_2r_3^\top\\
r_3r_1^\top&r_3r_2^\top&r_3r_3^\top
\end{bmatrix}$$

e4c627d1ff62315425ddd92072805c0c63bd5063: $$(\mathcal{G}_t \mathcal{G}_t^\top)_{1,2}
=
r_1r_2^\top$$

37331043daf5953d924dfdd63acda5106a675ae0: $$\Delta W_t = -\eta_t L_t^{-1/4} \mathcal{G}_t R_t^{-1/4}$$

%%
## Drawing
```compressed-json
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
```
%%