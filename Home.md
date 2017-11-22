## Image Classification using Neural Networks 
### (Using tensor flow/theano and kearas , python)


## Feature generation 

In additional to the feature generation using default Image processing libraries ( openCV, PIL etc i python), CNNs can be trained to identify objects and can be generalized to just detect features like 
* shape of the object detected
* color
* orientation 
* relative size
* if the object is in the foreground or background 

## Experiements in Image classification - 
### _( Case : Online Apparel portal dress classification )_

**Step 1 :** Collect training samples ( Here jeans v/s Indian traditional dress )

I used as low as 150 images for both classes to train.
![Indian Dresses Training Set](https://github.com/tomtillo/ImageClassification/blob/master/indian.JPG)
Sample training subset of Indian dresses

![Jeans Training set] ("https://github.com/tomtillo/ImageClassification/blob/master/indian.JPG")
Sample training subset of jeans


**Step 2 :** Build the train model with epoch = 1 


***

```
Epoch 1/1
300/300 [==============================] - 9s - loss: 0.3757 - acc: 0.8967 - val_loss: 1.1921e-07 - val_acc: 1.0000

Running epoch: 1

Epoch 1/1
44/300 [===>..........................] - ETA: 4s - loss: 1.1921e-07 - acc: 1.0
108/300 [=========>....................] - ETA: 2s - loss: 1.1921e-07 - acc: 1.0
172/300 [================>.............] - ETA: 1s - loss: 1.1921e-07 - acc: 1.0
236/300 [======================>.......] - ETA: 0s - loss: 1.1921e-07 - acc: 1.0
300/300 [==============================] - 5s - loss: 1.1921e-07 - acc: 1.0000 -
val_loss: 1.1921e-07 - val_acc: 1.0000 

```

***

**Step 3 : **Run a sample validation  
Validation size = 15 images ( for both classes ) 
Got a validation accuracy of 100% - ( after running the training 

I ran a sample validation with 
Step 4 : Train with epoch = 100 
Build a train model running it on 100 epochs. 

