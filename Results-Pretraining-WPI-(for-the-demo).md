_**Experiment Setup and Hyper-Parameters**_

As an alternative to our few-shot training approach and for the purpose of deploying a working model on the demo website, we used the 1000 labeled samples per language from the WPI dataset to perform fully-supervised training. 

For the preprocessing pipeline applied on our (train) datasets, we refer to the [README](https://gitlab.hpi.de/till.nowakowski/masterproject-art-historical-documents/-/wikis/Approaches-and-Implementation-Details)

- We trained for 100 epochs and used early stopping to stop the training earlier in case our validation accuracy surpassed our threshold (`acc_threshold_for_early_stopping` command line argument, default: `0.95`) 
- We used a batch size of `16`
- We used a split of: 70%/10%/20% to split the 4000 WPI images into train, validation and test sets
- Before splitting the datasets we randomly shuffle the images to ensure that the languages are distributed evenly over the splits. Additionally, this should ideally distribute possible outlier images (e.g. blank pages) better across the train, val and test sets. 
- We used a learning rate of `0.001` without a learning rate scheduler

In the following, we show evaluation plots (from Wandb) for the pretraining on the IMPACT dataset (trained for 100 epochs for completeness). The plots were smoothed using Exponential Moving Average with an smoothing factor of `0.8`:

**_Train Loss_**
![train_loss_wpi](uploads/9fd071bcef95fb4c1a0073cb6f29f6db/train_loss_wpi.png)

**_Training Accuracy per step_** 
![train_acc_step_wpi](uploads/e11f0c733c19d0f3f952f30af71f795f/train_acc_step_wpi.png)

**_Training Accuracy per epoch_**
![train_acc_epoch_wpi](uploads/574eaca9f838ffd4dc87d512f2f07e66/train_acc_epoch_wpi.png)

**_Validation Loss_**
![val_loss_wpi](uploads/54a43b323e5a6bd71a903c2fe5e1f044/val_loss_wpi.png)

**_Validation Accuracy per epoch_**
![train_acc_epoch_wpi](uploads/dcab892125d7fdbf1223e420310a1bbe/train_acc_epoch_wpi.png)

**_Precision on the test dataset_**
![precision_wpi](uploads/bcd7a56f2e9832f5ce54e618b6148bbc/precision_wpi.png)

**_Accuracy on the test dataset_** 
![accuracy_wpi](uploads/e31aa44cdcd471e07c482315f5b26bb0/accuracy_wpi.png)

**_F1-Scores on the test dataset_** 
![f1_wpi](uploads/2b8c61b4abd546c009cf8c5a83d6f26d/f1_wpi.png)

**_Overall test accuracy: 0.873_**

Additionally, we also implemented [SmoothGradCam](https://github.com/frgfm/torch-cam) visualizations of the gradients during the training and in the following show the visualizations for one mini-batch of train data at the last epoch of training:

[torchcam_wpi.pdf](uploads/f057c5dede68e9b1b76884f0855e603e/torchcam_wpi.pdf)