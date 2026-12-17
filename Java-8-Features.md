# Java 8 Features

### 1) Why java 8 is introduced?

Java 8 was introduced by oracle in march 2014.

It makes Java programming more concise, flexible, and suitable for modern application development, especially for processing collections and writing cleaner code.

Before Java 8, developers had to write a lot of boilerplate code.

Java had several limitations especially when working with collections, writing repetitive code, handling multiple threads, and processing large amount of data.

### 2) Main reasons Java 8 was introduced:

1. **Reduce boilerplate code**

   Lambda expressions allow us to write shorter code.

   ```java
   names.forEach(name ->System.out.println(name));
   ```

2. **Support functional programming**

   Java introduced Lambda expressions and Functional Interfaces.

3. **Simplify collection processing**

   The Stream API makes filtering, mapping, sorting, and grouping collections easier.

   ```java
   numbers.stream().filter(n ->n%2==0).forEach(System.out::println);
   ```

4. **Handle null values better**

   `Optional` was introduced to reduce problems related to `NullPointerException`.

5. **Improve date and time handling**

   The new Date and Time API (`LocalDate`, `LocalDateTime`, `ZonedDateTime`, etc.) was introduced because the old `Date` and `Calendar` APIs had several limitations.

6. **Improved Interface Flexibility**

   Default methods allowed Java to add new methods to interfaces without breaking existing implementations.

7. **Support asynchronous programming**

   `CompletableFuture` provided better support for asynchronous operations.

8. Support parallel Processing

9. Simplified method calls1

### 3) What are the new Java 8 Features?

| Features |
| --- |
| 1. Lambda Expressions |
| 2. Functional Interfaces |
| 3. Stream API |
| 4. Method References |
| 5. Default Methods |
| 6. Static Methods in Interfaces |
| 7. Optional class |
| 8. New Date and Time API |
| 9. CompletableFuture |
| 10. Collectors API |
| 11. Base64 API |
| 12. Nashorn JavaScript Engine |
| 13. forEach() |
| 14. Parallel streams |

### 4) What is Lambda expression?

It is an anonymous function without name, return type and access modifier and having only one → lambda symbol.

(parameter) → expression

It is used to implement functional intefaces in a concise and readable way.

They can have zero, one or multiple parameters.

### 5) Why do we use Lambda Expressions?

- It supports functional programming.
- It reduces boilerplate code.
- It makes code shorter and more readable.
- It is commonly used with Stream API.
- It is used to provide implementation for functional interfaces.

### 6) Can lambda expression be used with any interface?

No it can only be used with functional interfaces because they contain only one abstract method.

### 7) What is functional interface?

The interface which contains only one abstract method and can have any number of default and static methods.

They can have only one functionality to exhibit.

It is used to provide reference to a lambda expressions.

eg : - Runnable, Callable, Action Listener, Comparable, Predicate, Function, Consumer, Supplier

### 8) Which annotation is used for functional interface?

`@FunctionalInterface`

It gives you security that incase if you by mistake add 2 abstract methods or removes all the abstract methods then compiler will throw compile time error.

### 9) Can functional interface extends another functional interface?

yes but the total number of inherited abstract methods must remain exactly one.

### 10) What if the parent and child interfaces declares the same abstract method?

```java
interface Parent {
    void show();
}

@FunctionalInterface
interface Child extends Parent {
    void show();
}
```

Yes, this is a valid functional interface. Although the child interface redeclares the same abstract method as the parent interface, it is considered only one abstract method because both methods have the same signature. Therefore, `Child` satisfies the functional interface rule and can be used with a lambda expression.

### 11) What are the built in functional interfaces?

1) Predicate

2) Consumer

3) Supplier

4) Function

### 12) What are Predicates?

It is a predefined functional interface which contains only one abstract method `test(T t)`.

It takes only one input and returns boolean values as output.

Whenever we want to check some boolean condition then you can go for predicates.

### 13) What are functions?

It is a predefined functional interface which contains only one abstract method `apply(T t)`.

It takes only one input and returns only one output(Not necessary a boolean value).

It can be anything return type is not fixed.

### 14) What are cosumers?

It is a predefined functional interface which contains only one abstract method `accept(T t)`.

It takes only one input and never return anything they just consume.

It is used for logging,printing data,sending notifications,updating objects,processing records.

### 15) What are supplier?

It is predefined functional interface which contains only one abstract method `get()`.

It provides or supplies data without taking any input. It returns value using it’s get() method.

It is used to generate data, return default values lazy initialization create object on demand fetch configuration values.

### 16) What is difference between Predicate, Function, Consumer,Supplier?

| Functional Interface | Input | Return Type | Main Method | Purpose |
| --- | --- | --- | --- | --- |
| Predicate<T> | 1 input | `boolean` | `test(T t)` | Check/test a condition |
| Function<T, R> | 1 input | `R` | `apply(T t)` | Transform one value into another |
| Consumer<T> | 1 input | `void` | `accept(T t)` | Consume/process a value |
| Supplier<T> | No input | `T` | `get()` | Supply/provide a value |

### 17) What is stream api?

It is used to process and transform collections object in a functional and declarative way without modifying the original data source.

It does not store data.

It can be traversed only once.

Once a terminal operation is executed the stream is consumed and cannot be reused.

It follows lazy execution meaning intermediate operations are executed only when a terminal operation is called.

### 18) Does Stream modify original collection?

No stream operations does not modify original collection they create a new stream for processing.

### 19) Why stream api?

It reduces boilerplate code, improves readability and supports parallel processing.

### 20) What are intermediate operations?

They are used to process and transform stream data and return a new stream.

They do not produce final result.

They are executed lazily.

They are used to transform, filter, sort or manipulate data before a terminal operation called.

example: `filter()`, `map()`, `sorted()`, `distinct()`, `limit()`, `skip()`, `flatmap()`

### 21) What are terminal operations?

It executes the stream pipeline and produce the final result.

Once the terminal operation is executed the stream cannot be reused.

example: `collect()`, `count()`, `forEach()`, `reduce()`, `findFirst()`

### 22) What is difference between map and flatmap

| map() | flatMap() |
| --- | --- |
| It takes each element and transforms it into another element. | It takes each element, transforms it into a Stream, and then combines all the resulting Streams into a single Stream. |
| It is used for One-to-one transformation | It is used for One-to-many transformation |
| It does not flatten nested streams. | It Flattens nested Streams |
| It Returns transformed values | It Returns flattened values |
| It is Used for simple transformations | It is Used for nested collections |

### 23) What is optional class?

It is a container class.

It is used to handle null values and avoid null pointer exception.

It represents a value that may or may not be present.

### 24) Methods present inside optional class

| Method | Purpose |
| --- | --- |
| `isPresent()` | Checks whether a value exists |
| `isEmpty()` | Checks whether a value is absent |
| `get()` | Retrieves the value |
| `orElse()` | Returns a default value if empty |
| `orElseGet()` | Returns a value using a Supplier if empty |
| `orElseThrow()` | Throws an exception if empty |
| `ifPresent()` | Executes code if value exists |
| `map()` | Transforms the value |

### 25) Difference between optional.of() and optional.ofNullable()

**Optional.of()** is used when we sure that the value is not null.

If a null value is passed it throws NullpointerException.

**Optional.ofNullable()** is used when the value may or may not be null.

It handles null values without throwing an Exception.

**Note:** Optional.of() is used when the value is definitely present while

Optional.ofNullable() is used when the value may be null.

### 26) Which one do you use more in projects, Optional.of() or Opational.ofNullable()?

I mostly use Optional.ofNullable() because database queries, API responses and external data can return null values.

### 27) What is method reference?

It is shorthand notation for lambda expression that allows us to refer to an existing methods or constructors directly using :: operator.

It is a concise way to refer to an existing method or constructor using :: operator.

Types of Method References:

1) Static method Reference

2) Instance method reference of a particular object

3) Instance method reference of an arbitary object

4) Constructor reference

### 28) Can method reference replqce every lambda expression?

No method reference can only be used when a lambda expression simply calls an existing method.

### 29) What are default methods in java8?

It is used to provide method implementations inside interfaces.

Without affecting implementation classes we can add any number of default methods to the interface.

We can declare them using the default keyword, and implementing classes can either use them or override them.

### 30) What is the main purpose of default methods?

Main purpose is to achieve backward compatibility. They allow developers to add new methods with implementation to existing interfaces without forcing all implementing classes to modify their code.

### 31) What are static methods in java8?

Static methods are belong to the interface rather than implementing classes or objects.

They are declared using the static keyword and contain their own implementation.

We can call them directly using the interface name.

They are mainly used to provide utility or helper methods related to the interface.
