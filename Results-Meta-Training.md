_**Experiment Setup and Hyper-Parameters**_

In this experiment, we added 50 labeled samples per language from the target domain into the pretraining on the source domain to provide the model some meta information about target domain image characteristics. Additionally, we extended the output dimension of the linear classifier to 10 which corresponds to the sum of the languages of the source and the target domain. Even though we have one shared language, Dutch, we still use two output neurons, one for the Dutch images belonging to the source domain and the other one for the Dutch images belonging to the target domain.  
 
For the preprocessing pipeline applied on our (train) datasets, we refer to the [README](https://gitlab.hpi.de/till.nowakowski/masterproject-art-historical-documents/-/wikis/Approaches-and-Implementation-Details)

- We trained for 100 epochs and used early stopping to stop the training earlier in case our validation accuracy surpassed our threshold (`acc_threshold_for_early_stopping` command line argument, default: `0.95`) 
- We used a batch size of `16`
- We used a split of: 70%/10%/20% to split the 3000 IMPACT images into train, validation and test sets
- Before splitting the datasets we randomly shuffle the images to ensure that the languages are distributed evenly over the splits. Additionally, this should ideally distribute possible outlier images (e.g. blank pages) better across the train, val and test sets. 
- We used a learning rate of `0.001` without a learning rate scheduler

In the following, we show evaluation plots (from Wandb) for the pretraining on the IMPACT dataset (trained for 100 epochs for completeness). The plots were smoothed using Exponential Moving Average with an smoothing factor of `0.8`:

**_Train Loss_** ![train_loss_meta](uploads/df145d1ff402984fe9956fbfc170bc4a/train_loss_meta.png)

**_Training Accuracy per step_** ![train_acc_step_meta](uploads/27e629fe3255ca984129b7823ecffd7a/train_acc_step_meta.png)

**_Training Accuracy per epoch_** ![train_acc_epoch_meta](uploads/753729556bbfe171d658042deaef10ec/train_acc_epoch_meta.png)

**_Validation Loss_** ![val_loss_meta](uploads/016905d7b4bf62f5a9bd63de0532a384/val_loss_meta.png)

**_Validation Accuracy per epoch_** ![val_acc_epoch_meta](uploads/c16ea68c8d0a72b00e0e5cdb43d6c93b/val_acc_epoch_meta.png)

**_Precision on the test dataset_** ![precision](uploads/b9cc1757e2a1f0fb8b68316b707b5d70/precision.png)

**_Accuracy on the test dataset_** ![accuracy](uploads/f12b2417e15df56f2938182be7596865/accuracy.png)

**_F1-Scores on the test dataset_** ![f1](uploads/452c0d3dd3e7fd7920034972b09a0227/f1.png)

**_Support sets of the test dataset_** 


![support](uploads/b4610b00b920a9904d89bae1b699f518/support.png)

**_Overall test accuracy: 0.571_**

Additionally, we also implemented [SmoothGradCam](https://github.com/frgfm/torch-cam) visualizations of the gradients during the training and in the following show the visualizations for one mini-batch of train data at the last epoch of training:

 [torchcam_meta.pdf](uploads/3a271cc5edac9c58957dbf47b51fc0c4/torchcam_meta.pdf)