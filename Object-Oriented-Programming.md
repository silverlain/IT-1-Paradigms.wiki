# [August 2016] Object-Oriented Programming
A programming paradigm based on the concept of objects which may contain data in the form of fields, often known as attributes, and procedures, often known as methods. OOP designs computer programs as objects which interact with one another. The most popular OOP languages are class-based, meaning objects are instances of classes, which typically also determine their type. Many of the most widely used programming languages are multi-paradigm programming languages that support OOP in some degree, typically in combination with imperative, procedural programming. These include Java, C++, C#, Python, PHP, Ruby, Perl, Delphi, Objective-C, Swift, Common Lisp, and Smalltalk.

# [August 2016] Classes and Prototypes
OOP languages typically use inheritance for code reuse and extensibility in the form of either classes or prototypes.  Classes contain definitions for the data format and available procedures for a given type or class of object, which may also contain data and procedures (class methods) themselves. Objects are instances of classes. OOP has class variables as data which belong to the class as a whole, instance variables or attributes as data which belong to individual objects, and member variables which refer to both the class and instance variables defined by a particular class. OOP has class methods which belong to the class as a whole and have access only to class variables and inputs from the procedure call, as well as instance methods which belong to individual objects and have access to instance variables for the specific object they are called on, inputs, and class variables.

# [August 2016] Abstract Classes
Are classes that cannot be instantiated into objects, and exist only for the purpose of inheritance into other "concrete" classes which can be substantiated. The 'final' keyword in Java prevents a class from being subclassed, a method from being overridden or hidden by subclasses, or a variable from being initialized more than once.

# [August 2016] Inheritance
Allows classes to be arranged in "is-a-type-of" hierarchy relationships, with all data and methods available to the parent superclass also appearing in the child subclass with the same names. Subclasses can override the methods defined by superclasses.

# [August 2016] Object Composition
Describes when objects can contain other objects in their instance variables. For example, an object in the Employee class might contain (points to) an object in the Address class. Composition represents a "has-a" relationship, such as every Employee object has a place to store an Address object.

# [August 2016] Composition-Over-Inheritance
An OOP principle that classes should achieve polymorhpic behavior and code reuse over composition rather than inheritance from a base or parent class.

# [August 2016] Polymorphism
In OOP, describes when calling code is agnostic as to whether an object belongs to a parent class or one of its descendants. Thus methods of a class can be called without knowing which implementation it requires, since polymorphism will call the correct method.

# [August 2016] Encapsulation
A strong form of abstraction or information hiding where a class disallows calling code from accessing internal object data and forces access through methods only, preventing external code from being concerned with the internal workings of an object and encouraging decoupling. For example, some languages like Java let classes enforce restrictions explicitly by denoting internal data with the 'private' keyword and designating methods intended for use by code outside the class with the 'public' keyword. Methods may also be designed public, private, or intermediate levels such as protected (which typically allows access from other objects of the same class, but not objects of a different class). Other languages such as Python only enforce this through convention, such as making private methods that have names that start with an underscore.

# [August 2016] Late Binding
AKA dynamic binding, is a programming mechanism in which the method being called upon an object or the function being called with arguments is looked up by name at runtime. Contrasts to early binding or static binding, in which the compilation phase fixes all types of variables and expressions and stored in the compiled program as an offset in the virtual method table ("v-table"). While late binding is much less efficient than early binding, its advantage is that it does not require the compiler to reference the libraries that contain the object at compile time (making the compilation process more resistant to version conflicts). However, this is not a concern in JIT-compiled languages such as .NET or Java since the v-table is created at runtime by the virtual machine against the libraries as they are being loaded into the running application.

# [August 2016] Dynamic Dispatch
In OOP, it is the responsibility of the object, not any external code, to select the procedural code to execute in response to a method call, typically by looking up the method at run time in a table associated with the object.