This pages explains how to train a machine learning model R and how to use it with the Distiller.

## Generate training and test set

To generate a training set you will need a dataset. Distiller is automatically able to generate training and testing files from [SEMEVAL keyphrase extraction 2010 challenge](http://www.anthology.aclweb.org/S/S10/S10-1.pdf#page=43) dataset, so for this guide we will use this one. At the time of writing, the dataset is unofficialy mirrored [here](https://github.com/snkim/AutomaticKeyphraseExtraction). Otherwise, you can easily find the dataset simply by googling it.

To generate the training set data, you should first prepare the dataset folder by **moving** all the `train.*.stem` and `test.*.stem` files from the `train` and `test` folders into two folders called `train_answer` and `test_answer` respectively. Note that depending on where you obtained the dataset, these folders may already exist, or it may already exist one of them.

To generate the training and test set, run Distiller with the following parameters:
``
-v -cp pipeline -o /output/folder/ -d "path/to/semeval/dataset" -t semeval
``

Where
- `pipeline` is the name of the pipeline you will be using, for example `fastKE`;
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
save("model",file="model.RData")
```
Now, you have file called `model.RData` containing a machine learning model ready to be used to predict how likely a candidate keyphrase is an actual keyphrase. 

Performing this operation on the whole test set is straightforward:
```R
predictions <- read.csv("semeval.test.txt",stringsAsFactors = TRUE)
predictions$score <- predict(model,newdata = predictions, type="response")
```
Now you can use this data to calculate precision, recall and F-Score, or you can include the model in your custom Distiller pipeline.

## Include the model in a pipeline

> Note: this instruction are for XML configuration of the Distiller. At the moment, we don't provide instructions for configuring Distiller using Java code, but you can look at the [Distiller Factory class](https://github.com/ailab-uniud/distiller-CORE/blob/master/src/main/java/it/uniud/ailab/dcore/DistillerFactory.java) to have an idea of how to replicate the instructions contained in this section.

To include the model in a pipeline, you just have to add the RCaller bridge which will take care of calling R in your configuration file. To do that, you will need to specify:
- The path of your newly trained model
- The parameters for R's ``predict`` function (if any)
- The packages required by R to perform the prediction.

For example, for logistic regression, you may specify an annotator as follows:
```XML
    <bean id="mlEvaluator"
          class="it.uniud.ailab.dcore.wrappers.external.RCallerEvaluator">
        <property name="modelPath" value="/home/user/models/model.RData"/>
        <property name="modelParameters" value="type=&quot;response&quot;"/>
    </bean>
```
The file specified in the `modelPath` should point to a `RData` file. That file **must** containe a variable called `model` that contains the pre-trained model that will be used by R to calculate predictions. `modelParameters` should instead contain the parameters for R's `predict` function. For example, in this case, Distiller will run the following R code:

```R
# we will have the candidate keyphrases in a variable called predictions
predictions <- #...

load(/home/user/models/model.RData)
predictions$score <- predict(model,newdata = predictions,type="response")
```
You can use other algorithms as well. For example, the `nnet` package offers an implementation of multi layer perceptron neural networks.

To train the model, you can use the following code:
```R
# same code as before to load and rebalance...

model = nnet(formula,
             size = length(attr(terms(formula),"variables")) * 2,
             entropy=T,data = semeval_train_rebalance)
save("model",file="nnet.RData")

```

The code for using a model trained with the `nnet` package is the following:
```XML
    <bean id="mlEvaluatorNnet"
              class="it.uniud.ailab.dcore.wrappers.external.RCallerEvaluator">
        <property name="modelPath" value="/home/user/models/nnet.RData"/>
        <property name="modelParameters" value="type=&quot;raw&quot;"/>
        <property name="requires" value="nnet" />
    </bean>
```
The code is almost the same as before: the differences are the parameters of the model and the addition of the property `requires`, which instructs R to load the `nnet` package.