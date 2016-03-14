This pages explains how to train a machine learning model R and how to use it with the Distiller.

## Generate training and test set

To generate a training set you will need a dataset. Distiller is automatically able to generate training and testing files from [SEMEVAL keyphrase extraction 2010 challenge](http://www.anthology.aclweb.org/S/S10/S10-1.pdf#page=43) dataset, so for this guide we will use this one. At the time of writing, the dataset is unofficialy mirrored [here](https://github.com/snkim/AutomaticKeyphraseExtraction). Otherwise, you can easily find the dataset simply by googling it.

To generate the training set data, you should first prepare the dataset folder by **moving** all the `train.*.stem` and `test.*.stem` files from the `train` and `test` folders into two folders called `train_answer` and `test_answer` respectively. Note that depending on where you obtained the dataset, these folders may already exist, or it may already exist one of them.

To generate the training and test set, run Distiller with the following parameters:
``
-v -cp pipeline -o /output/folder/ -d "path/to/semeval/dataset" -t semeval
``

Where
- `pipeline` is the name of the pipeline you will be using, for example `fastKE.xml`;
- `/output/folder/` is the path where the Distiller will write the train and test set files, for example `C:\Semeval`, or `/home/user/`;
- `path/to/semeval/dataset` is the path where you have put the gold standard, using the folder structure described above.

## Training the model

The R code below illustrates how to train a simple logistic regression model to calculate the odds of a ngram to be an actual keyphrase.

```R
# Load the training set
semeval_train <- read.csv("semeval.training.txt",stringsAsFactors = TRUE)

# Take some time to analyze it!
summary(semeval_train)

# We use just simple statistical features here.
formula = SEMEVAL2010 ~ 
  Freq_Sentence + 
  Height + 
  LifeSpan + 
  Depth 

# Optional: balance the dataset to obtain a better positive/negative ratio
semeval_train_positives = semeval_train [ which (semeval_train$SEMEVAL2010 == 1),]
semeval_train_negatives = semeval_train [ which (semeval_train$SEMEVAL2010 == 0),]

train_sample = sample(nrow(semeval_train_negatives),9 * nrow(semeval_train_positives))
semeval_train_negatives = semeval_train_negatives [train_sample,]
semeval_train_rebalance = rbind(semeval_train_positives,semeval_train_negatives)
semeval_train_rebalance = semeval_train_rebalance[sample(nrow(semeval_train_rebalance)),]

# Train the model
model = glm(formula,  
            family=binomial(logit),data = semeval_train_rebalance)
```
Now, you have a machine learning model ready to be used to predict how likely a candidate keyphrase is an actual keyphrase. 

Performing this operation on the whole test set is straightforward:
```R
predictions <- read.csv("semeval.test.txt",stringsAsFactors = TRUE)
predictions$score <- predict(model,newdata = predictions, type="response")
```
Now you can use this data to calculate precision, recall and F-Score, or you can include the model in your custom Distiller pipeline.
