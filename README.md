# Comparing CAM heatmaps on DenseNet121, ResNet50 and VGG16

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MuhammadAli0078/cam-comparison-densenet-resnet-vgg/blob/main/cam_comparison_densenet_resnet_vgg.ipynb)

Class activation maps (CAMs) highlight the parts of an image a CNN used for its prediction. This notebook runs two CAM methods, Grad-CAM++ and Score-CAM, on three pretrained networks and scores how faithful each heatmap is.

## Results

Each row is the average over four images.

| Network | Method | Insertion AUC (higher is better) | Deletion AUC (lower is better) | Average drop (lower is better) |
|---|---|---|---|---|
| DenseNet121 | Grad-CAM++ | 0.522 | 0.101 | 15.2% |
| DenseNet121 | Score-CAM | 0.437 | 0.164 | 52.4% |
| ResNet50 | Grad-CAM++ | 0.364 | 0.134 | 21.0% |
| ResNet50 | Score-CAM | 0.367 | 0.183 | 21.5% |
| VGG16 | Grad-CAM++ | 0.329 | 0.093 | 53.4% |
| VGG16 | Score-CAM | 0.331 | 0.097 | 65.1% |

DenseNet121 with Grad-CAM++ has the best insertion score and the smallest average drop. The choice of method matters most on DenseNet121. On the other two networks the insertion scores for both methods are almost equal.

![Insertion AUC](images/insertion_auc.png)

![Average drop](images/average_drop.png)

## Same photo, three networks

The correct label is Shih-Tzu. DenseNet121 says Tibetan terrier, ResNet50 says Shih-Tzu and VGG16 says Pekinese. All three focus on the smaller dog.

![DenseNet121](images/dog_densenet121.png)

![ResNet50](images/dog_resnet50.png)

![VGG16](images/dog_vgg16.png)

## What the scores mean

- Insertion AUC starts from a blank image and adds the hottest pixels first. A good heatmap makes confidence rise quickly, so higher is better.
- Deletion AUC removes the hottest pixels first. A good heatmap makes confidence fall quickly, so lower is better. Section 6 of the notebook says the opposite. The table above follows the [RISE paper](https://arxiv.org/abs/1806.07421), which introduced the metric.
- Average drop masks the image with the heatmap and measures how much confidence is lost.

Each network explains its own top prediction, and the heatmaps come from its last convolutional stage (`denseblock4`, `layer4[-1]` and `features[28]`). With only four images, small gaps in the table may be down to chance.

## Run it

The images are not included. Make a ZIP called `data2.zip` with one folder per ImageNet class (for example `00001` for goldfish), upload it to `/content` in Colab, pick a GPU runtime and run every cell. The results are also saved as two CSV files.

The notebook is about 25 MB because of its saved images, so GitHub may not preview it. Use the Colab badge if it does not.

## Related

[densenet121-gradcam-scorecam](https://github.com/MuhammadAli0078/densenet121-gradcam-scorecam) is the DenseNet121 experiment on its own.
