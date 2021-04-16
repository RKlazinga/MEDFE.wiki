_By Luc Everse (4470397) and Rembrandt Klazinga (4674642)_
_luc@wukl.net, rembrandt.klazinga@hotmail.com_

# Paper Introduction
This blog covers our progress and conclusions in attempting to reproduce [**Rethinking Image Inpainting via a Mutual Encoder Decoder with Feature Equalizations** (Liu et al., 2020)](https://www.ecva.net/papers/eccv_2020/papers_ECCV/papers/123470715.pdf).
The paper shows state-of-the-art performance in image inpainting tasks on multiple datasets.
It achieves this by combining multiple methods that have individually reached state-of-the-art performance, and by introducing a new technique for range and spatial equalisation.
The network uses an encoder-decoder architecture with multiple added components, shown below.

![Topology](https://i.imgur.com/oDUBk2i.png)

To train this architecture, the authors use 6 loss functions:
* Direct reconstruction loss on the output image
* Reconstruction loss on an intermediate image from the structure branch (labeled Ffst in the image above)
* Reconstruction loss on an intermediate image from the texture branch (labeled Ffte in the image above)
* Perception loss based on VGG-16 activations from [Johnson et al. (2016)](https://arxiv.org/pdf/1603.08155.pdf)
* Style loss based on the Gram matrix of VGG-16 activations
* Adversarial loss based on [Yu et al. (2018)](https://arxiv.org/pdf/1801.07892.pdf)

# Project Plan
At the start of the project, we decided that we wanted to perform a full reimplementation, without looking at any existing code.
We believe such a restricted replication has additional value, since it tests the conciseness and clarity of a paper's method. If such a replication is succesful, it implies the ideas from the paper are more generalisable (since they can be reproduced code-independently).
Specifically, our goal was to replicate the results shown in figure 5 of the paper:

![Figure 5](https://i.imgur.com/CLVpMoP.png)

For this replication, we built the network architecture from scratch in PyTorch, using only the information provided in the paper as a guide.
Wherever the paper links to other contemporary inpainting papers (these are listed in the Discussion), we directly used that code if possible: we are only replicating one paper, after all.

# Results
Our replication ran into multiple problems. As such, our best results were achieved with some of the proposed components turned **off**.
Two example outputs from our network are shown.

Firstly, if only the reconstruction losses are used, the network converges to a coherent but poor approximation of a face .
It does show some "understanding" of anatomy, lighting, where shadows fall and where hair should end. However, any fine details are omitted, since adding those details would likely just increase the reconstruction loss unless it got their position exactly right.
![Reconstruction Only](https://i.imgur.com/H2AlvWz.png)

The loss component that would be most likely to fix this problem and add details is adversarial loss.
However, in our implementation the use of adversarial loss only introduces a form of structured noise, as can be seen below.
![Adversarial](https://i.imgur.com/Q1zRecZ.png)

There are some components that are still disabled in these cases, namely the BPA function and style and perceptual losses. The former simply adds noise to the network output without contributing to the quality. The latter cause issues with convergence entirely: even with a lowered weight, they seem to dominate the gradient descent, and prevent other, more reasonable losses from taking effect.

# Discussion
There are many reasons why attempting to reproduce the results of others is valuable: if you succeed, it gives strong credibility to the paper's methods, more than only peer reviews can provide. If instead you fail, this can still say valuable things about the paper under study, without discrediting its findings: perhaps the method that is being proposed is viable and reproducable, but the communication by the authors was lacking. We believe this paper to be such a case.

In the process of reproducing this paper without using the code, we experienced many difficulties because the authors often omitted crucial details that any reproduction would need. Many components are poorly documented, or not documented at all. 
We identify two categories of problems with the paper: a lack of information about the authors methodology, and a lack of information on how other methods were integrated with this one.

Firstly, the authors' methods are unclear in the following ways:
- Training
   - The paper does not specify any hyperparameters related to training, except for the learning rate. We left the other hyperparameters at their default values.
   - The paper does not describe the training process in detail. It is only mentioned that the CelebA dataset took 6 epochs to train, and that data augmentation was performed "such as flipping". The size of the dataset after this unspecified augmentation is not given. We do not augment the dataset.
- Convolutions
   - Apart from one component, the paper never specifies kernel sizes, padding, stride or other settings of the (de)convolutions. We estimated these values using papers the authors referenced.
   - Critically, the paper never states the number of input or output features of any of the convolutions: we were forced to make an educated guess based on the shape of blocks in figure 3.
   - The paper contains an explicit error, saying there are "6 convolutions [and] 5 deconvolutions" when in fact our TA had to confirm for us that there are 6 of both.
- Network
   - The paper does not contain any variation of the phrase "regularisation" once. We chose to use batch normalisation where we deemed it appropriate. 
   - In a similar vein, the paper never specifies the activation function for any of the components: we used ReLU, although some of the paper the authors reference used Leaky ReLU instead.
   - On multiple occasions, the proposed method requires rescaling a feature map (eg. from 512x32x32 to 256x64x64). While there are numerous ways to do this, the authors never specify what method is used in the paper. We opted for (de)convolutions with kernel sizes equal to the stride.

Secondly, the authors integrate various other state-of-the-art techniques into their paper. We list these below and discuss for each technique how it was described and how we integrated it.
- Residual blocks with dilated convolutions are placed between the encoder and decoder. The shape and settings of these blocks are not given, so we copied the settings of the referenced paper.
- Partial convolutions are used in the branch structures. Although the number of channels for this structure is not given, the kernel size thankfully is.
- The method by which the adversarial loss is implemented and integrated with the rest of the network is not specified: the topology, hyperparameters and training method of the discriminator are not given. Instead, the paper only references the earlier publication that introduced adversarial loss for image inpainting. We adapted an existing implementation of this adversarial loss to modern PyTorch.

Because of the many unspecified variables involved, and due to our limited resources in both time and compute power, our reproduction was not able to properly test the claims made by the paper: our implementation of BPA certainly did not improve the output in the way the authors suggest, but that may be the result of any of a dozen possible incongruities between our implementation and that of the authors.

Hence, it would be incorrect to say that our failure to reproduce implies that the method is not reproducible.
Instead, we would claim that the paper itself is severely lacking in the details required to perform any reasonable reproduction.

# Conclusion
Although the paper under study contains many valuable concepts for the field of image-inpainting, we are unsure how other researchers would be able to separate the wheat from the chaff, so to speak. Perhaps a reproduction of this paper could take place in the future, if it utilised more computational resources and occasionally used the author's code to look up crucial details.

We would like to thank our TA, Yunqiang Li, for giving us the support and freedom to go in this ambitious (and likely to fail) direction.

Despite the ostensible failure of this replication, we found the project tremendously valuable. It gave us hands-on experience working with many state-of-the-art deep learning methods, and we learned a lot from interpreting the results. What's more, it also showed us what _not_ to do if we were ever to write a paper we intended to be reproducible.

- Luc Everse & Rembrandt Klazinga