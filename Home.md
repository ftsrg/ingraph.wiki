### Docs

* [TinkerPop Reference](https://tinkerpop.apache.org/docs/3.2.1-SNAPSHOT/reference/)

### ANTLR

* [Installation guide for Ubuntu](http://askubuntu.com/a/547589/415610)
* [ANTLR Development Tools](http://www.antlr.org/tools.html) Note that the old ANTLR IDE is not supported anymore, you have to use and Eclipse/IntelliJ/NetBeans plug-in.
  * For the Eclipse plug-in, go to the **Eclipse Marketplace** and install the [ANTLR 4 IDE](https://github.com/jknack/antlr4ide#installation).

### OpenCypher code

* Generate the Eclipse project with `mvn eclipse:eclipse`.
* In the `grammar` project, remove the erroneous entity from the **Build path**.
* Move the `openCypher/grammar` files to the `src/main/test` directory of the `grammar` project.
* **Java Compiler** | **Errors/Warnings** | **Deprecated and restricted API** | **Forbidden reference (access rule)**: **Warning**.
