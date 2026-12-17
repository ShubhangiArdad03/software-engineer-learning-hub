# Java 9 to Java 17 Features

## Java 9 Features

### 1) Collection Factory Methods: List.of(), Set.of(), Map.of() – Immutable Collections

When we create a collection that should not be modified after initialization.

We cannot modify them because they return unmodifiable collections.

If we try to add, remove, or update elements, Java throws UnsupportedOperationException.

If we need a mutable collection, we can create a copy using ArrayList, HashSet, or HashMap.

### 2) Optional.ifPresentOrElse()

It is used to perform different actions depending on whether a value is present or absent in an Optional object.

For example, if a user name is available, we can print the user name; otherwise, we can print a message saying that the user name is not available.

The main advantage is that we can handle both present and empty cases without explicitly writing an if-else condition or calling isPresent().

---

## Java 10 Features

### 1) Local Variable Type Inference – var

Before Java 10, we had to explicitly declare the data type.

But var allows the Java compiler to automatically identify the data type of a local variable based on the value assigned to it.

### 2) Optional.orElseThrow()

It is used to retrieve a value from an Optional object.

Java 10 introduced the no-argument version of orElseThrow().

If the value is present then it returns the value.

If the value is not present then it throws NoSuchElementException.

### 3) Collectors.toUnmodifiableList()

It is used to collect Stream elements into an unmodifiable List.

Once we created list, we cannot add, remove, or replace elements.

If we try to modify the list, Java throws UnsupportedOperationException.

It does not allow null elements.

---

## Java 11 Features

### 1) String.isBlank()

It checks whether a String is Empty ("") or Contains only whitespace characters, such as spaces, tabs, or line breaks.

It returns true if the String is empty or contains only whitespace, and returns false if the String contains at least one non-whitespace character.

It is useful for validating API request fields and preventing blank input.

### 2) Predicate.not()

It is a static method that returns the negation of a given Predicate.

Means it reverses the condition: if the original Predicate returns true, the negated Predicate returns false and if the original Predicate returns false, the negated Predicate returns true.

### 3) HttpClient (java.net.http)

It is a standard HTTP Client API in the java.net.http package.

It is used to communicate with external APIs and microservices using HTTP methods such as GET, POST, PUT, and DELETE.

It supports both synchronous communication using send(), which blocks the calling thread until the HTTP response is received, and asynchronous communication using sendAsync(), which returns a CompletableFuture.

It reduces the need for third-party HTTP client libraries for common HTTP communication requirements.

### 4) Files.readString()

It is present in the java.nio.file.Files class.

It is used to read the entire contents of a file into a String.

Before Java 11, developers commonly used BufferedReader, FileReader, or Files.readAllBytes() to read file contents.

Java 11 makes this operation simpler with Files.readString().

---

## Java 14 Features

### Switch Expressions

It is an enhanced version of the traditional switch statement.

It allows a switch to return a value directly.

It allows standard arrow-style switch syntax.

We can use multiple values in a single case when they should produce the same result.

It works well with enums.

We can execute multiple statements inside a case using curly braces {}.

**What is yield?**

yield is used when a case block contains multiple statements and needs to return a value.

---

## Java 15 Features

### Text Blocks (three double quotes)

It is used to write multiline String literals using three double quotes (""").

Before Text Blocks, we had to use String concatenation, newline characters, and escape sequences to create multiline Strings.

Text Blocks make multiline Strings easier to write, read, and maintain.

Text Blocks only create a String. They do not automatically convert JSON into a Java object or validate JSON syntax.

---

## Java 16 Features

### 1) Records

Records are a special type of class that is designed to hold immutable data with much more compact and concise syntax compared to traditional classes.

Before Records, we need to write a lot of boilerplate code in a simple data carrying class like fields, constructors, getters, equals(), hashCode(), toString().

But with Records we just need to define the data in a single line and java automatically generates everything for you.

They are useful for DTOs and other classes whose primary purpose is to hold data.

**Important Features of record:**

1. Record is a final class so we cannot inherit it which means we cannot extend it with another class.
2. Record components are implicitly private and final (immutable Object) so we cannot access them out of the scope and we cannot change it’s value.
3. But if a record is holding mutable object like List then we can change it’s value.
4. We can implement interfaces in Records.
5. We can define custom methods and constructors.
6. Records can have static fields and static methods.

### 2) Pattern Matching for instanceof

Traditionally whenever we want to check the type of an object then we use instanceof and then we have to explicitly cast the object before using it.

But Pattern Matching for instanceof allows us to perform type checking, casting and variable declaration in a single operation.

We can also add conditions in pattern matching.

### 3) Stream.toList()

It is used to collect the elements of a Stream into a unmodifiable List.

It provides a simpler alternative to collect(Collectors.toList()) when an unmodifiable result is acceptable.

If we try to modify a List returned by Stream.toList(), Java throws an UnsupportedOperationException at runtime.

---

## Java 17 Features

### 1) Sealed Classes and Interfaces

They are a way to control inheritance.

They allow you to restrict which classes or interfaces can extend or implement a particular class or interface and prevents all others from doing.

They provide a controlled inheritance using the sealed, permits, final, and non-sealed keywords.

In simple terms instead of anyone can extends your class you explicitly decide who is allowed. If any other class tries to extend Shape then it will give compile time error.

**Sealed Classes rules:**

1) All permitted subclasses must define a modifier either final, or sealed or non-sealed. means when a class extends sealed class then it needs to decides the future hierarchy.

   1. Will it stop Inheritance (final)
   2. Continue Controlled Inheritance (sealed)
   3. Open Inheritance Completely (non sealed)

2) Every permitted subclass must explicitly extend the sealed class means when you permit a class then it is mandatory to class to extend it otherwise it will not compile.

3) Every permitted subclasses must belong to the same package as the sealed class otherwise we will get compile time error but for non sealed classes we are not getting any error.

### 2) Pattern Matching for switch case

It allows us to check an object's type and perform operations based on that type directly inside a switch statement or expression.

We can declare variables in cases.

We can also add conditions in the cases.

We can also have null cases.
