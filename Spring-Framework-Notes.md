# SPRING

### 1) What is spring?

1. It is a complete and modularized framework which is developed by Rod Johnson in 2003.
2. It is used to build enterprise java applications.
3. It is lightweight and open-source framework.
4. It has key features such as IOC, Dependency Injection, AOP, Transaction management, Integration Support.
5. It can easily integrate with another framework (Hibernate, JDBC).
6. It makes our application loosely coupled.
7. It supports all types of applications such as web based and desktop based.

### 2) What is IOC?

1. The Inversion Of Control is the core component of spring framework.
2. It is a design principal where the responsibility of object creation is not done by developer.
3. We are providing metadata to the IOC Container by using xml or through annotations.
4. Using this metadata, the IOC Container is creating and managing objects (beans), stores them in a memory and inject them into another object as required.
5. This achieves Dependency Injection and we can make our application loosely coupled.
6. i.e IOC manages the complete lifecycle of the Object.

### 3) What are the Types of IOC Container?

There are two types of IOC Container

1. BeanFactory (Basic Container)
2. ApplicationContext (Advanced Container)

### 4) Difference Between BeanFactory and ApplicationContext

| Feature | BeanFactory | ApplicationContext |
| --- | --- | --- |
| Container Type | It is a Basic IoC Container | It is a Advanced IoC Container |
| Bean Creation | It follows Lazy Loading | It follows Eager Loading |
| Event Handling | It does not support Event Handling | It supports Event Handling |
| Internationalization (i18n) | It does not support internationalization | It supports Internationalization |
| AOP Support | It provide Limited support for AOP | It provide Full Support for AOP |
| Environment Support | It does not provide Environment Support | It provide Environment Support |
| Annotation Support | It provide Limited support for Annotation | It provide Full Support for Annotation |
| Enterprise Features | It does not provide Enterprise Features | It provide Enterprise Features |
| Commonly Used? | It is rarely used | It is most commonly used |

### 5) What is Dependency Injection?

1. Dependency Injection is a design principal where we get required objects (dependencies) from the Spring IoC Container.
2. We are not responsible for creating objects using new keyword. Instead,
3. We are providing metadata to the IOC Container by using xml or through annotations.
4. Using this metadata, the IOC Container is creating and managing objects (beans), stores them in a memory and inject them into another object as required.
5. Because of this we can make our application loosely coupled.

### 6) What are the Types of Dependency Injection?

There are three types of Dependency Injection:

1. **Constructor Injection** (Recommended)
2. **Setter Injection**
3. **Field Injection** (Generally not recommended)

#### 1. Constructor Injection (Recommended):

In Constructor Injection the dependencies are injected using Constructors.

#### 2. Setter Injection:

In Setter Injection the dependencies are injected using setter methods.

#### 3. Field Injection (Generally not recommended):

In Field Injection the dependencies are directly injected into the field.

Spring uses reflection to inject the dependency.

### 7) Difference between Constructor and Setter injection

| Constructor Injection | Setter Injection |
| --- | --- |
| The dependencies are injected using Constructors. | The dependencies are injected using setter methods. |
| Constructor injection will not overrride Setter injection value | Setter injection will overrride Constructor injection value |
| Partial Injection is not possible | Partial Injection is possible |
| Constructor injection makes bean class object as immutable | Setter injection makes bean class object as mutable |
| It Ensures all mandatory dependencies are provided during object creation. | It Does not enforce mandatory dependencies. |
| It is Easier to write unit tests | It is More difficult to write unit tests. |
| It Prevents NullPointerException | It does not Prevents NullPointerException |

### 8) Difference between Constructor and Field injection

| Constructor Injection | Field Injection |
| --- | --- |
| It is Recommended and preferred by Spring. | It is Not recommended by Spring. |
| It supports `final` fields. | It does not support `final` fields. |
| It is easier to write unit tests. | It is More difficult to write unit tests. |
| Dependencies are clearly visible through the constructor. | Dependencies are hidden inside the class. |
| Constructor injection makes bean class object as immutable | It Does not support immutability. |
| It Does not use reflection for injection. | It Uses reflection for injection. |
| It Ensures all mandatory dependencies are provided during object creation. | It Does not enforce mandatory dependencies. |
| It Prevents NullPointerException | It does not Prevents NullPointerException |

### 9) Why Constructor Injection is Recommended?

1. It Ensures all mandatory dependencies are provided during object creation.
2. It supports `final` fields hence it makes bean class object as immutable.
3. It improves Unit testing.
4. Dependencies are clearly visible through the constructor.
5. It Prevents NullPointerException.
6. It Prevents Circular Dependencies Early.
7. `@Autowired` is optional when there is only one constructor.

### 10) What are Scopes?

1. A **Scope** defines how many bean objects Spring will create and how long those objects will live in the IoC container.
2. Bean scope defines the lifecycle and visibility of a Spring bean within the IoC container.

# Types of Scopes

## Core Scopes

1. Singleton (Default)
2. Prototype

## Web Scopes

1. Request
2. Session
3. Application
4. WebSocket

| Scope | Objects Created |
| --- | --- |
| Singleton | 1. It is default scope in spring. 2. It creates **only one instance** of the bean and returns same instance everytime. |
| Prototype | 1. It creates **new bean instance every time when it is requested** and returns different instance everytime. |
| Request | 1. It returns one bean instance per HTTP Request. |
| Session | 1. It one bean instance per User Session. |
| Application | 1. It returns one bean instance per Web Application. |
| WebSocket | 1. It returns one bean instance per WebSocket Session. |

### 11) What is spring bean lifecycle?

A) The Spring Bean Lifecycle describes the process through which a bean is created, initialized, used, and destroyed by the Spring IoC container.

B) When the Spring container starts, it creates the bean i.e. instantiation, injects required dependencies, executes initialization methods such as `@PostConstruct`, and makes the bean available for use. When the application shuts down, Spring calls destruction methods such as `@PreDestroy` to release resources.

1. Spring Container Starts

   ↓

2. Bean Created (Instantiation) Constructor

   ↓

3. Dependencies Injected

   ↓

4. Initialization Methods Called `@PostConstruct`

   ↓

5. Bean Ready to Use

   ↓

6. Application Running

   ↓

7. Container Shutdown

   ↓

8. Destroy Method Called `@PreDestroy`
