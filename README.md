# Literature-Reviews-on-CV-and-ML

Literature-Reviews-on-CV-and-ML is a collection of written literature reviews (paper summaries) of published computer vision and machine learning research, for students and readers who want a plain-language walkthrough of a paper's ideas and math.

![Page from the review of "Fully Convolutional Networks for Semantic Segmentation": the key contributions of the FCN paper and a table comparing FCN accuracy with earlier methods on PASCAL VOC, NYUDv2 and SIFT Flow](docs/screenshot.png)

I am composing literature reviews on published articles regarding Computer Vision and Machine learning. I am using this opportunity to learn the theoretical aspects of the industry.

## Reviews

| Paper | arXiv | Review | Date |
|---|---|---|---|
| *Fully Convolutional Networks for Semantic Segmentation*, Jonathan Long, Evan Shelhamer, Trevor Darrell (CVPR 2015) | [1411.4038](https://arxiv.org/abs/1411.4038) | [PDF](<Literature Review of 1411.4038 - Simon Tian.pdf>) · [Word (.docx)](<Literature Review of 1411.4038 - Simon Tian.docx>) | November 2023 |

### What the FCN review covers

1. Introduction to semantic segmentation (pixel-wise labelling vs. image labelling)
2. CNNs and image classification (AlexNet, VGG, GoogLeNet, ResNet)
3. From classification to segmentation (why spatial information is lost in fully connected layers)
4. Prior progress on image segmentation (hand-crafted features, Texton Forests, Graph Cuts, Selective Search, R-CNN)
5. From CNN to FCN approaches, with a CNN vs. FCN comparison table
6. The composition of an FCN, with formulas: convolution, fully convolutional adaptation (1x1 convolution), pooling and strided convolution, upsampling / deconvolution (transposed convolution), skip connections, ReLU activation, softmax pixel-wise classification
7. Key contributions of the FCN paper, including its reported accuracy on PASCAL VOC, NYUDv2 and SIFT Flow
8. Post-FCN works: SegNet, U-Net and DeepLabv2 (dilated / atrous convolution)

## How to read

Open the PDF directly on GitHub, or download the `.docx` to edit it in Microsoft Word, Google Docs or LibreOffice. There is no code to install or run.

## Project structure

```
Literature Review of 1411.4038 - Simon Tian.pdf    review of the FCN paper (PDF)
Literature Review of 1411.4038 - Simon Tian.docx   same review (Word source)
docs/screenshot.png                                 a page from the review, used above
```

## License

No license file is included in this repository.
