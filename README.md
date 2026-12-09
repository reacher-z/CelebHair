# CelebHair

CelebHair is a CelebA-based dataset for hairstyle recommendation. The KSEM 2021 paper describes its data collection, face-shape classification, and hairstyle classification.

[Read the paper](https://doi.org/10.1007/978-3-030-82153-1_27) · [Open preprint](https://arxiv.org/abs/2104.06885) · [Research guide](https://yuxuan.world/research/papers/celebhair/) · [Citation metadata](CITATION.cff)

## CelebHair Framework

A visual layout of our data collection framework: 

![image-20211123101213358](https://tva1.sinaimg.cn/large/008i3skNly1gwov2x86b5j30r10g1wfg.jpg)

## Faceshape Classification

Five classes of face shapes and their classification results: 

![image-20211123100423516](https://tva1.sinaimg.cn/large/008i3skNly1gwouus2wu6j30l109h75r.jpg)

## Hairstyle Classification

Ten classes of hairstyles available in the Hairstyle30k dataset:

![image-20211123100852698](https://tva1.sinaimg.cn/large/008i3skNly1gwouzfolmuj30kn0b1myv.jpg)

## Data Description

The distribution of different face shapes and hairstyles in *CelebHair*: 

![image-20211123101339818](https://tva1.sinaimg.cn/large/008i3skNly1gwov4ezt78j315j0g73zr.jpg)

## Dataset comparisons

CelebHair adds hairstyle and face-shape labels to images from CelebA. The original paper reports 202,599 images, ten hairstyle classes, and five face-shape classes. [CelebHair, Table 6](https://arxiv.org/html/2104.06885v1#S4.T6)

Hairmony includes CelebHair in its comparison of hairstyle datasets by class coverage, annotation scheme, and image count. Its real-image evaluation uses an annotated FairFace subset. [Hairmony, Table 4](https://arxiv.org/html/2410.11528v1#A1.T4)

## Data access and face-shape experiment

- Get the source images and original CelebA annotations from the [official CelebA downloads and usage agreement](https://mmlab.ie.cuhk.edu.hk/projects/CelebA.html). For the additional CelebHair attributes, see the [landmark feature formulas](https://arxiv.org/html/2104.06885v1#S3.T4) and [label schema](https://arxiv.org/html/2104.06885v1#S4.T5).
- The [face-shape experiment](https://arxiv.org/html/2104.06885v1#S3.SS2) used YOLOv4 with 416 × 416 inputs and five classes. The paper describes 800 training and 200 test images per class, and [Table 2](https://arxiv.org/html/2104.06885v1#S3.T2) reports 95.73% average precision at an IoU threshold of 0.5.
- The public tree contains the [Darknet implementation](faceshape_classification/darknet/) and [example detection files](faceshape_classification/darknet/results/), with six recorded detections across the heart and round classes. To rerun training, supply the annotated split, Darknet dataset and model configuration, and initial weights separately. The full CelebHair annotation archive is also separate from this repository.
