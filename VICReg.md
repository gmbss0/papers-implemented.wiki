# VICReg: VARIANCE-INVARIANCE-COVARIANCE REGULARIZATION FOR SELF-SUPERVISED LEARNING

## Motivation
One of the main challenges in self-supervised learning is to prevent the collapse of the learned represenations: across different features of on represenation and across different samples. VICREg tackles this problem by introdcing two regularization terms with the goal of:
1. maintaining variance of feature across samples above a threshold,
2. decorrelating the features within a representation.

The authors claim to not be dependant on techniques like: "weight sharing between the branches, batch normalization, feature-wise
normalization, output quantization, stop gradient, memory banks, etc.". Moreover, the proposed architecture supports multi-modal representation learning. 

## Related Work
VICReg follows the line of work on joint-embedding-architectures, where two branches of one model are trained to produce similar representations for different augmentations of the same input (e.g. two views of the same image). Contrastive methods have reached good results in the recent years (pull representation of two views together and push representations of different inputs apart. However, these methos require big batch sizes and ofter rely on effective techniques for finding informative dissimilar inputs. Another line of work tries to avoid the collapse of representations by sharing weights between branches and applying several hacks: knowledge distillation, batch-wise or feature-wise normalization, stop-gradient operations ... A paper I enjoyed within this line of work is [Emerging Properties in Self-Supervised Vision Transformers](https://arxiv.org/pdf/2104.14294.pdf) (DINO). Although impressive and interesting most of these architectures work thanks to complicated tricks that are not theoretically grounded. 

## Architecture
VICReg introduces following loss terms to prevent the collapse of representations:
* Variance:  a hinge loss to maintain the standard deviation (over a batch) of each feature of
a representation above a given threshold. -> force model to produce different representations for different inputs
* Invariance: mean squared difference of representations of two branches -> force model to output similar representation for both branches
* Covariance: a term that attracts the covariances (over a batch) between every pair of
(centered) features (elements of one representation) towards zero. -> Decorrelate features of representation to avoid informational collapse (representation of cats is a vector of 1s, dogs is a vector 3s ...).

Note: Variance and Covariance terms are applied individually to two branches -> can have different architectures and input modality.

The architecture consist of two encoders (may have identical or differing architecture) and two so-called expanders. The expanders are simple MLPs. While the output of the encoders is used for downstream tasks (referred to as representations by the authors), the representations are passed to the expanders to compute so-called embeddings. The losses described above are then applied on the embeddings. According to the authors the expander have following purpose:
1. eliminate information by which two represenations differ (probably same inutition to why [SimCLR](https://arxiv.org/pdf/2002.05709.pdf) uses projection heads...)
2.  "expand the dimension in a non-linear fashion so that decorrelating the embedding variables will reduce the dependencies (not just the correlations) between the variables of the representation vector." (In my opinion this could be elaborated more by the authors. I know "correlation" as a specific type of the broader concept of "dependence". Would be interesting to know exactly what the intuition of the authors was)

The architecture is summarised in the image below, together with the description written by the authors of the paper. Note that s(Z,Z') is the invariance term.
 
<p align="center">
 <img width="600" alt="image" src="https://user-images.githubusercontent.com/62936465/186668581-9f3eb055-c187-4053-9a34-8a401aa7b0dc.png">
</p>
 

## Resources
* [VICReg paper](https://arxiv.org/pdf/2105.04906.pdf)
* [Meta AI implementation](https://github.com/facebookresearch/vicreg)
* [NYU lecture: 10P – Non-contrastive joint embedding methods (JEMs) for self-supervised learning (SSL)](https://www.youtube.com/watch?v=EBrbaD2zyuo&t) 