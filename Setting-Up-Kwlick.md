## Using as a library

* Go the main github page of [Kwlick](https://github.com/Jaysmito101/Kwlick)

* Go the the `jars` folder. ( or Click [here](https://github.com/Jaysmito101/Kwlick/tree/master/jars) )

* Now you have multiple choices
  * If you want to use this for making games or apps only and not to learn about games engines it is better to download `Kwlick.jar` which does not have the source making it bit smaller in size
  * If you want to Learn about game engines more it is better to go with the `Kwlick(with source).jar` which also has the source code.

* Then if you are using an IDE add the jar you downloaded as an external library.

* If you are not using an IDE you can just place it in your class path and use it for compilation.

## Compiling and Running with the Jar

If you are using any IDE like IntelliJ or Eclipse just adding the jar to external dependencies will do it!

Or, If you are using any build system(like Gradle or Maven) check out their specific guides.

If not then :-

It is recommended to create come `Batch` or `Shell` scripts for compiling your program if you are not using any IDE or any build system.

You can see that most examples and demos use something like this(most have `.bat` files)

So, for compiling (Application with entry point `App.java`) :

    javac -cp .;Kwilick.jar App.java

OR

    javac -cp .;Kwilick(with source).jar App.java

And for Running :

     java -cp .;Kwilick.jar App

OR

     java -cp .;Kwilick(with source).jar App


## Using From Source

* Clone the repository:

      git clone https://github.com/Jaysmito101/Kwlick.git

* Delete everything other than the `src` folder.

* Just place the `com` folder from the `src` folder in your project source.

* The classes will get compiled as per your imports so no need to worry about anything else.

Done!