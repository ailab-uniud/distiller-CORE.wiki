We follow the original [Java Code Conventions](http://www.oracle.com/technetwork/java/index-135089.html). Please read them if you're new to Java. If you're an experienced Java Developer, read them anyway, since it's a good reminder on how Distiller's code should look like.

In addition to the standard conventions, we would like to stress that:
* Variable names **must** be meaningful.
* You should put everything in the right package. Our default package is `it.uniud.ailab.dcore`. So, put `Annotator`s in the `annotation.annotators` package, `Annotation`s in the `annotation.annotations` package, and so on.
* Don't write boilerplate code. Before writing something trivial, check if it has already been done. We have a nice `utils` package that does many useful things. 
* **Write comments.** Undocumented code will not be accepted.
* Comments should be in [standard Javadoc style](http://www.oracle.com/technetwork/java/javase/documentation/codeconventions-141999.html#16838). 
* ~~Everything that is not private must be documented, but it's good practice to comment every variable and method.~~
* Actually, everything **must** be documented: classes, methods, variables, etc.
* Write comment in proper English. Avoid abbreviations if not strictly needed. Cite your sources. We expect comments in academic paper quality level.