Annotators are the core of the Distiller framework. They can:
* read the document and its structure
* read annotations produced by other annotators
* wrap 3rd party libraries (e.g. Stanford CoreNLP)
* communicate with online 3rd party services (e.g. TagMe)
* implement the actual KE algorithms
* write on the Blackboard and on (portions of the) document using these different kinds of knowledge.

Technically speaking, to write an Annotator the only thing required is to subclass the [Annotator](https://github.com/ailab-uniud/distiller-CORE/blob/master/src/main/java/it/uniud/ailab/dcore/annotation/Annotator.java) abstract class. 

Every class in the `Annotator` class will be invoked by the Distiller using the `annotate` method. This method receives in input the `Blackboard` and a `DocumentComponent`. Thus, the annotator can read from the Blackboard, from the whole document (as it's contained on the Blackboard) and from the single component that it's given as input parameter. 

An annotator should then process the part of the document (i.e. the `DocumentComponent`) it has received and write back the information it generated on the `DocumentComponent` and on the `Blackboard`. This information, as mentioned at the beginning of this page, can be generated in any way the developer needs. 

For example, the [OpenNlpBoostrapper Annotator](https://github.com/ailab-uniud/distiller-CORE/blob/master/src/main/java/it/uniud/ailab/dcore/wrappers/external/OpenNlpBootstrapperAnnotator.java) can split a text into sentences, then the sentences into tokens, then POS tag the tokens by wrapping the [Apache OpenNLP](http://opennlp.apache.org) library. 

Another example is the [Statistical Annotator](https://github.com/ailab-uniud/distiller-CORE/blob/master/src/main/java/it/uniud/ailab/dcore/annotation/annotators/StatisticalAnnotator.java), that processes simple statistical information about the document. This `Annotator` simply counts the occurrences of words, so it obviously doesn't need to wrap any external library to do its task.

Why do `Annotator`s receive in input a single part of the document, instead of the whole one? For example, image that we have a multilanguage document. The OpenNLP Bootstrapper can be called on any portion of the document using different language models, so that portions of the document written in different languages can be correctly analyzed.

This basic concept should be enough to you to start developing your own `Annotator`. To get deeper understanding, please check how other `Annotator`s are made: you will easily get all the information you need.

To understand how to develop the `Annotation`s that `Annotator`s produce, please read [[Writing Annotations]].