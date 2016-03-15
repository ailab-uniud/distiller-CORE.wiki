**NOTE:** By now Distiller is far from a stable version, so the informations contained in this page may be not up to date with the latest release.

## Running Distiller

To run Distiller, you'll need to build it from source. If you haven't already, please read [[How to build Distiller]].

Distiller is a command line application based on Java 8. To run it, you'll have to open a terminal or a command prompt and navigate to the path where you have previously downloaded and built Distiller. The compiled JAR file should be located in the `target` folder.

Suppose we have a dataset located in the `~/distiller/dataset` folder and we want to extract keyphrases from the documents contained in that folder. To perform this task, you should run the Distiller with the following parameters:

```bash
cd target
java -Dexec.args=-Xmx4G -jar dcore-0.2.jar  -o ~/distiller/output -d ~/distiller/dataset/  -cp fastKE -v 
```

Distiller will look in the folder after the `-d` parameter. The output will be saved in the folder after the `-o` parameter. `-v` sets the Distiller in verbose mode. `-cp` specifies which of the default, packaged pipelines the Distiller should use. Please note that the parameter `-Dexec.args=-Xmx4G` sets the maximum RAM limit of the Distiller process to 4 gigabytes: this is necessary due to the low default Java settings and due to the RAM-hungry libraries used by the Distiller.

The output saved in `~/distiller/output/` will consist in a `csv` file per document contained in the input folder.

Note: to let Distiller analyze just a file and not an entire folder, you can specify the `-f file` parameter instead of `-d`. 

## Pipelines

Other pipelines included in the Distiller and usable via the `-cp` parameter, by now, include:
+ `defaultKE`: machine-learning based keyphrase extraction (requires [R](http://www.r-project.org)).
+ `fastKE`: fast, but imprecise keyphrase extraction.
+ `lemmatizer`: a lemmatizer for the Italian language.
+ `stemmer`: a stemmer for the Italian and English language.

To use a custom pipeline use the `-c path` parameter. `path` should point to a valid XML Distiller configuration file.