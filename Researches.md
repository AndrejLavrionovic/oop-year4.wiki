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
