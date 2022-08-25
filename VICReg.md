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

## Resources
* [VICReg paper](https://arxiv.org/pdf/2105.04906.pdf)
* [Meta AI implementation](https://github.com/facebookresearch/vicreg)