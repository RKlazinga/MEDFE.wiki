# Paper Introduction
This blog covers our progress and conclusions in attempting to reproduce [**Rethinking Image Inpainting via a Mutual Encoder Decoder with Feature Equalizations** (Liu et al., 2020)](https://www.ecva.net/papers/eccv_2020/papers_ECCV/papers/123470715.pdf).
The paper shows state-of-the-art performance in image inpainting tasks on multiple datasets.
It achieves this by combining multiple methods that have individually reached state-of-the-art performance, and by introducing a new technique for range and spatial equalisation.
The network uses an encoder-decoder architecture with multiple added components, and is shown below.

![Topology](https://i.imgur.com/oDUBk2i.png)

# Project Plan
At the start of the project, we decided that we wanted to perform a full reimplementation, without using existing code.
Specifically, our goal was to reproduce the results shown in figure 5 of the paper:

![Figure 5](https://i.imgur.com/CLVpMoP.png)

# Results
Our code reproduction failed to reach the performance indicated by the paper, as can be observed in the images below.

![Reconstruction Only](https://i.imgur.com/H2AlvWz.png)

With Adversarial 
![Adversarial](https://i.imgur.com/Q1zRecZ.png)
[insert the best images we have here]

# Discussion
There are many reasons why attempting to reproduce the results of others is valuable: if you succeed, it gives strong credibility to the paper's methods, more than only peer reviews can provide. If instead you fail, this can still say valuable things about the paper under study, without discrediting its findings: perhaps the method that is being proposed is viable and reproducable, but the communication by the authors was lacking. We believe this paper to be such a case.
In the process of reproducing this paper without using the code, we found that the network used by the authors contains numerous components that are poorly documented, or not documented at all:

- Apart from one component, the paper never specifies kernel sizes, padding, stride or other settings of the (de)convolutions
- The paper contains an error, saying there are "6 convolutions [and] 5 deconvolutions" when in fact our TA had to confirm for us that there are 6 of both
- The paper does not contain any variation of the phrase "regularisation" once, it was up to us to determine when and how regularisation should be applied.
- In a similar vein, the paper never specifies the activation function for any of the components
- Critically, the paper never states the number of input of output features of any of the convolutions: we were forced to make an educated guess based on the shape of blocks in figure 3
- On multiple occasions, the proposed method requires rescaling a feature map (eg. from 512x32x32 to 256x64x64). While there are numerous ways to do this, the authors never specify what method is used in the paper.
- The paper makes use of many other state-of-the-art techniques proposed in the last 3 years. However, it is rare for the paper to also specify how those techniques are used.
- The paper uses multiple loss functions, one of which is an adversarial loss. The method by which this adversarial loss is implemented and integrated with the rest of the network is not specified: the topology, hyperparameters and training method of the discriminator are not given. Instead, the paper only references the earlier publication that introduced adversarial loss for image inpainting. Due to time constraints and the lack of information, we were not able to integrate adversarial loss with our network.

Hence, it would be incorrect to say that our failure to reproduce implies that the method is not reproducible.
Instead, we would claim that the paper itself is severely lacking in the details required to perform any reasonable reproduction.
