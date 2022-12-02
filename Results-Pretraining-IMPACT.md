_**Experiment Setup and Hyper-Parameters**_

The first training that we conducted consisted of using the 500 samples per language from the IMPACT dataset and train a ResNet-18 feature extractor in a fully-supervised learning setting to generate some first results. 

For the preprocessing pipeline applied on our (train) datasets, we refer to the [README](https://gitlab.hpi.de/till.nowakowski/masterproject-art-historical-documents/-/wikis/Approaches-and-Implementation-Details)

- We trained for 100 epochs and used early stopping to stop the training earlier in case our validation accuracy surpassed our threshold (`acc_threshold_for_early_stopping` command line argument, default: `0.95`) 
- We used a batch size of `16`
- We used a split of: 70%/10%/20% to split the 3000 IMPACT images into train, validation and test sets
- Before splitting the datasets we randomly shuffle the images to ensure that the languages are distributed evenly over the splits. Additionally, this should ideally distribute possible outlier images (e.g. blank pages) better across the train, val and test sets. 
- We used a learning rate of `0.001` without a learning rate scheduler

In the following, we show evaluation plots (from Wandb) for the pretraining on the IMPACT dataset (trained for 100 epochs for completeness). The plots were smoothed using Exponential Moving Average with an smoothing factor of `0.8`:

**_Train Loss_** ![train_loss](uploads/313c61834cde79fb715fe602f68f3441/train_loss.png)

**_Training Accuracy per step_** ![train_acc_per_step](uploads/5ad02db0ab73f819ff9da7c3ad732291/train_acc_per_step.png)

**_Training Accuracy per epoch_** ![training_accuracy_epoch](uploads/2a06775c164a7cdf3b042178224571fd/training_accuracy_epoch.png)


**_Validation Loss_** ![val_loss_pretraining](uploads/729db276fd4103363db76e4ff282b740/val_loss_pretraining.png)

**_Validation Accuracy per epoch_** ![val_accuracy_epoch](uploads/4fde39aa911bdd454dbbf1665c94407e/val_accuracy_epoch.png)

**_Precision on the test dataset_** ![precision_pretraining](uploads/71cc5f6855a226d8eb1781a8b0809b3f/precision_pretraining.png)

**_Accuracy on the test dataset_** ![accuracy_pretraining](uploads/da4ed3930df773f7ccdfe5e32d0df873/accuracy_pretraining.png)

**_F1-Scores on the test dataset_** ![f1_pretraining](uploads/d5546a5fafb14c51c0002acc3dc60264/f1_pretraining.png)

**_Overall test accuracy: 0.978_**

Additionally, we also implemented [SmoothGradCam](https://github.com/frgfm/torch-cam) visualizations of the gradients during the training and in the following show the visualizations for one mini-batch of train data at the last epoch of training:

[torchcam_pretraining.pdf](uploads/a5cc1c5c5ee1492ce0a5e7a3f933f952/torchcam_pretraining.pdf)