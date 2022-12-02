In this experiment, we performed few-shot training for the different K-Way N-Shot settings that we introduced in the [README](https://gitlab.hpi.de/till.nowakowski/masterproject-art-historical-documents/-/blob/main/README.md). We used the "baseline++" classifier design as our default design.
For the preprocessing pipeline applied on our (train) datasets, we refer to the [README](https://gitlab.hpi.de/till.nowakowski/masterproject-art-historical-documents/-/blob/main/README.md)

We report the classification results for each of the settings. Throughout each setting we used the same following hyper-parameters:

- We trained for 25 epochs
- We used a batch size of `16` for the validation and test sets. However for, the small train sets we used a fixed batch size of 4 so that the last mini-batch has no remainder regardless of the few-shot setting (value for N)
- We used a learning rate of `0.3` without a learning rate scheduler. This higher learning rate seemed to work better in this settings compared to the smaller learning rate of `0.001` we used during the pretraining

In the following, we show evaluation plots (from Wandb) for the different few-shot settings. For the following results we used the same meta trained model whose results we have reported in this wiki page: [Results Meta Training](https://gitlab.hpi.de/till.nowakowski/masterproject-art-historical-documents/-/wikis/Results-Meta-Training) The plots were smoothed using Exponential Moving Average with an smoothing factor of `0.8`:

<details><summary>Setting: K=4, N=5</summary>

**_Train Loss_**
![train_loss_5](uploads/95188cdc1c25b6cafc4363e27f16038b/train_loss_5.png)

**_Training Accuracy per step_**
![train_acc_step_5](uploads/1a0b8679ee1e655845ab53d474e800e0/train_acc_step_5.png)

**_Training Accuracy per epoch_**
![train_acc_epoch_5](uploads/d19c97f7592ac60614bce819dd0bd328/train_acc_epoch_5.png)

**_Validation Loss_**
![val_loss_5](uploads/9bb2f7fd9ac30d5473088209c713669b/val_loss_5.png)

**_Validation Accuracy per epoch_**
![val_acc_epoch_5](uploads/198235835d63360a4002836b2a1a500e/val_acc_epoch_5.png)

**_Precision on the test dataset_** ![precision]
![precision_5](uploads/b0c227c605185366ce987ba2abffe238/precision_5.png)

**_Accuracy on the test dataset_** ![accuracy]
![accuracy_5](uploads/7185e28055e7612c41e96d7eedeed5d0/accuracy_5.png)

**_F1-Scores on the test dataset_** ![f1]
![f1_5](uploads/026722ca86d1b88e24532472e910a0d3/f1_5.png)

**_Overall test accuracy: 0.540_**

</details>

<details><summary>Setting: K=4, N=10</summary>

**_Train Loss_**
![train_loss_10](uploads/e07337eb173f30b8747958b5748e2d01/train_loss_10.png)

**_Training Accuracy per step_**
![train_acc_step_10](uploads/ae180c5bae24715e472b78e8bbab5077/train_acc_step_10.png)

**_Training Accuracy per epoch_**
![train_acc_epoch_10](uploads/299af53f1f361db8da2320ea96a01b30/train_acc_epoch_10.png)

**_Validation Loss_**
![val_loss_10](uploads/9c6f25885084307af791a77ab34c8610/val_loss_10.png)

**_Validation Accuracy per epoch_**
![val_acc_epoch_10](uploads/dee665d3736667bc06928b68b36760ce/val_acc_epoch_10.png)

**_Precision on the test dataset_** 
![precision_10](uploads/7abe96c94162d18a0a48bafa79206d39/precision_10.png)

**_Accuracy on the test dataset_** 
![accuracy_10](uploads/bf9a8d5eca3adbdc5d0ca0b12c97a333/accuracy_10.png)

**_F1-Scores on the test dataset_** 
![f1_10](uploads/5ac074b5f15a4d135af658a555e0170c/f1_10.png)

**_Overall test accuracy: 0.645_**

</details>

<details><summary>Setting: K=4, N=25</summary>

**_Train Loss_**
![train_loss_25](uploads/70b1e892cc2e778da72fa1f97f3f72a8/train_loss_25.png)

**_Training Accuracy per step_**
![train_acc_step_25](uploads/0ef3f8f7a8c4930a515cc1551e08b881/train_acc_step_25.png)

**_Training Accuracy per epoch_**
![train_acc_epoch_25](uploads/9752f563261d7b4be7eaaec7e662a006/train_acc_epoch_25.png)

**_Validation Loss_**
![val_loss_25](uploads/cb6833af08c13ddae4108e184cb6ed0a/val_loss_25.png)

**_Validation Accuracy per epoch_**
![val_acc_epoch_25](uploads/a0c83857352cddcc47d0dd14e9eff069/val_acc_epoch_25.png)

**_Precision on the test dataset_** 
![precision_25](uploads/335d9c66849a42a11e94334571b916ff/precision_25.png)

**_Accuracy on the test dataset_** 
![accuracy_25](uploads/740b247a20ea725f92de577c7bb1cee5/accuracy_25.png)

**_F1-Scores on the test dataset_** 
![f1_25](uploads/e63dc5d49fa3affda597af7a059ac410/f1_25.png)

**_Overall test accuracy: 0.655_**

</details>

<details><summary>Setting: K=4, N=50</summary>

**_Train Loss_**
![train_loss_50](uploads/cfb00699a3c57d46543a201489bc5b24/train_loss_50.png)

**_Training Accuracy per step_**
![train_acc_step_50](uploads/3bf07666bccdec0f750a91d3863a4898/train_acc_step_50.png)

**_Training Accuracy per epoch_**
![train_acc_epoch_50](uploads/838bd779a1521d6d5bfd3008943b56d7/train_acc_epoch_50.png)

**_Validation Loss_**
![val_loss_50](uploads/deaa4ad54ac0794f22bbd1e73171238c/val_loss_50.png)

**_Validation Accuracy per epoch_**
![val_acc_epoch_50](uploads/d8abee877f14cf3ee9807cc395a3efbf/val_acc_epoch_50.png)

**_Precision on the test dataset_** 
![precision_50](uploads/c9380fc41e4908e1e53a5a39b00a1f2a/precision_50.png)

**_Accuracy on the test dataset_** 
![accuracy_50](uploads/b7367d8857b833abe08d15032029d0e4/accuracy_50.png)

**_F1-Scores on the test dataset_** 
![f1_50](uploads/73683e7edad875412e8e7061ce6f35c5/f1_50.png)

**_Overall test accuracy: 0.682_**

</details>


