### Java Reflection

Java reflection is a feature of Java programming language that allows to examine upon itself and manipulate internal properties of the program. Reflection is commonly used by programs to examine or modify the behavior of application running in the JVM.

![title](https://github.com/AndrejLavrionovic/oop-year4/blob/master/wiki/java-reflection-api.png)

* **Extensibility features** - *an application may make use of external, user-defined classes by creating instances of extensibility objects using their fully-qualified names.* 
    * Extensibility - is a systems design principle that describes a systemic measure of the ability to extend a system and the level of effort required to implement the extension.
* **Class Browsers and Visual Development Environments** - *needs to be able to enumerate the members of classes. Visual development environments can benefit from making use of type information available in reflection to aid the developer in writing correct code. Example of VDE could be JavaBeans configuration mode, where software components can be manipulated visually via a builder tool. The tool uses reflection to obtain the properties of Java components (classes) as they are dynamically loaded.*
* **Debuggers and Test Tools** - *Debuggers need to be able to examine private members on classes.* **Test harnesses can make use of reflection to systematically call a discoverable set APIs defined on a class, to insure a high level of code coverage in a test suite**.

#### Drawbacks of reflections.


* **Performance Overhead** - Because reflection involves types that are dynamically resolved, certain Java virtual machine optimizations can not be performed. Consequently, reflective operations have slower performance than their non-reflective counterparts, and should be avoided in sections of code which are called frequently in performance-sensitive applications.
* **Security Restrictions** - Reflection requires a runtime permission which may not be present when running under a security manager. This is in an important consideration for code which has to run in a restricted security context, such as in an Applet.
* **Exposure of Internals** - Since reflection allows code to perform operations that would be illegal in non-reflective code, such as accessing private fields and methods, the use of reflection can result in unexpected side-effects, which may render code dysfunctional and may destroy portability. Reflective code breaks abstractions and therefore may change behavior with upgrades of the platform.

### Instability

The software system consist of many components such as modules. Modules composed from packages that contain classes. Methods and fields are components of classes, so even line of code is part of entire system. The system itself could be considered as well designed when it broken down into independently deployable modules. With following by this principle the system may be defined as reusable, open, testable.

![Dependency cycle](http://twimgs.com/ddj/sdmagazine/images/sdm0503a/03sd.systema.jpg)
*Figure #1*

For a bunch of reasons the dependency cycle is evil. They make build order ambiguous, cause huge transitive dependency problems, and prevent independent reuse of modules. The good object oriented design follows the Acyclic Dependency Principle (ADP), which states that the dependencies among modules must be arranged in a Directed Acyclic Graph (DAG).

The experts considering that eliminating of dependency cycles is the first step for optimizing design, but must be done much more.

In the schema #2 that shown blow there are modules which also are not independently deployable. The document processor depends on both kind of savers. In good designed system 'if' statement must be replaced by polymorphism as shown on figure #3.

![Not fully independent](http://twimgs.com/ddj/sdmagazine/images/sdm0503a/03sd.systembsm.jpg)
*Figure #2*
![Polymorphism implementation](http://twimgs.com/ddj/sdmagazine/images/sdm0503a/03sd.systemcsm.jpg)
*Figure #3*

The Common Closure Principle is implemented here. The code with different value of volatility should be placed in different modules and modules should not depend of other modules with higher volatility.

#### Now we came to the general point of this research - Instability.

How to measure volatility? It is a difficult task. However, volatility can be represented as **instability**. That is the system that have high coefficient of instability, can be considered as volatile system, and vice-versa the stable system is involatile. Now in conclusion, by measuring instability we can estimate the degree of volatility.

Now we can discuss about instability and how it could be measured. Assume that many modules are dependent upon one module (X) so if we'll change that module, all other modules may need to be changed as well. We can consider that module X has lower coefficient of instability (module X - stable). The more incoming dependencies a module has, the harder it can be changed.

In figure 5 we can see that there are no modules that depend upon the module Y. It can be changed easily, moreover it has many reasons to be changed as module itself depend of many other modules.

Good design tell us that volatile code should be placed in module like Y, and involatile code must be placed in module like X.

![Stable module](http://twimgs.com/ddj/sdmagazine/images/sdm0503a/03sd.modulexsm.jpg) *Figure #4*
![Instable module](http://twimgs.com/ddj/sdmagazine/images/sdm0503a/03sd.moduleysm.jpg) *Figure #5*

Good design also demands that module like X should never depend upon module like Y. It makes module Y not changeable in situation when dependencies, which module Y depends upon, require flexibility.

![Bad dependency](http://twimgs.com/ddj/sdmagazine/images/sdm0503a/03sd.modulex-ysm.jpg) *Figure #6*

The measuring of instability will help to prevent the bed dependencies. So, if we'll declare all income dependencies as **Ca** - (Afferent Coupling), and output dependencies as **Ce** - (Efferent Coupling), and Instability as **I**, then we can calculate instability as:

> *I = Ce / (Ce + Ca)*

In conclusion need to say that classes or modules with low coefficient of instability must be abstract classes or interfaces.