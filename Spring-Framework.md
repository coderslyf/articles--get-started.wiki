Spring  is a MVC framework that provides comprehensive infrastructure support for developing Java applications.

Dependency Injection

Dependency Injection is a form of push configuration; the container "pushes" dependencies into application objects at runtime.
Types:
* Setter Injection: The injection of dependencies via JavaBean setter methods. Often, but not necessarily, each setter has a corresponding getter method, in which case the property is set to be writable as well as readable.
* Constructor Injection: The injection of dependencies via constructor arguments.
* Method Injection: A more rarely used form of Dependency Injection in which the container is responsible for implementing methods at runtime. For example, an object might define a protected abstract method, and the container might implement it at runtime to return an object resulting from a container lookup. The aim of Method Injection is, again, to avoid dependencies on the container API.


Reference http://www.wrox.com/WileyCDA/Section/Why-Use-the-Spring-Framework-.id-130098.html

JPA

Java Persistence API is a collection of classes and methods to persistently store the vast amounts of data into a database.

To reduce the burden of writing codes for relational object management, a programmer follows the ‘JPA Provider’ framework, which allows easy interaction with database instance. 


Hibernate

Hibernate is a high-performance Object/Relational persistence and query service

Hibernate maps Java classes to database tables and from Java data types to SQL data types

Hibernate sits between traditional Java objects and database server to handle all the work in persisting those objects based on the appropriate O/R mechanisms and patterns.

Hibernate takes care of mapping Java classes to database tables using XML files and without writing any line of code.

Provides simple APIs for storing and retrieving Java objects directly to and from the database.


Spring 
