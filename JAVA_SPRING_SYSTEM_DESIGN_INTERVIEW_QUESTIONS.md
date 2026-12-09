# Java, Spring, and System Design Interview Questions

A broad question bank for Java backend interviews. No finite list can include every question an interviewer might ask; this checklist covers the main concepts, practical scenarios, and common follow-ups in the workspace roadmap.

## How to use this list

- Start with the questions relevant to the role and your experience level.
- Practice explaining the concept, giving a concrete example, and naming a trade-off where useful.
- For scenario questions, state assumptions before proposing a solution.
- Add your own project-specific follow-ups as you encounter them.

## 1. Java

### Language fundamentals and object-oriented programming

- What are the main features of Java, and what does platform independence mean?
- What are the differences between the JDK, JRE, and JVM?
- What is bytecode, and how does Java code run?
- What are classes, objects, references, and constructors?
- What are encapsulation, inheritance, polymorphism, and abstraction?
- What is the difference between an interface and an abstract class?
- Can interfaces contain implemented methods? Which kinds?
- What is the difference between method overloading and overriding?
- What rules apply when overriding a method?
- Can static, private, or final methods be overridden?
- What is the difference between `this` and `super`?
- What is constructor chaining? Can constructors be inherited?
- What does `static` mean for fields, methods, and nested classes?
- What does `final` mean for variables, methods, and classes?
- What are access modifiers, and how do their visibility rules differ?
- Does Java use pass-by-value or pass-by-reference? Explain with an object example.
- What is composition, and when might it be preferable to inheritance?
- What are the SOLID principles? Give a practical example of one.
- What is the difference between an immutable object and a mutable object?
- How would you design an immutable class?

### Equality, strings, and common types

- What is the difference between `==` and `equals()`?
- What is the contract between `equals()` and `hashCode()`?
- What can go wrong if a class overrides `equals()` but not `hashCode()`?
- Why should objects used as hash-map keys generally be immutable?
- How does the String pool work at a high level?
- Why is `String` immutable? String is immutable, so its value cannot change after creation. This makes strings safe to share, reliable as map keys, and reusable through the string pool.
- What are the differences between `String`, `StringBuilder`, and `StringBuffer`?
- What does `intern()` do?
- What are wrapper classes and autoboxing/unboxing?
- What is the difference between `int` and `Integer`?
- What are `Optional`'s intended uses and common misuse cases?
- How do `Comparable` and `Comparator` differ?
- How would you sort objects by multiple fields?

### Collections and generics

- What is the Java Collections Framework?
- Compare `List`, `Set`, `Queue`, and `Map`.
- Compare `ArrayList` and `LinkedList`; what are their practical trade-offs?
- How does `HashMap` store and retrieve entries?
- How does a hash collision get handled in `HashMap`?
- What are `HashMap` capacity, load factor, and resizing?
- Why must equal keys have equal hash codes?
- What happens if a key changes after being inserted into a `HashMap`?
- Compare `HashMap`, `Hashtable`, and `ConcurrentHashMap`.
- How does `HashSet` enforce uniqueness?
- Compare `TreeMap`/`TreeSet` with hash-based collections.
- What are fail-fast iterators? Are they a thread-safety guarantee?
- What is the difference between `Iterator` and `ListIterator`?
- When would you use a queue, deque, or priority queue?
- What are generics, and why are they useful?
- What is type erasure?
- What do `<?>`, `<? extends T>`, and `<? super T>` mean?
- Explain PECS (Producer Extends, Consumer Super) with an example.
- Why can a `List<Integer>` not be assigned to a `List<Number>`?
- What are generic methods and bounded type parameters?

### Exceptions and resource handling

- What is the difference between checked and unchecked exceptions?
- Compare `Exception` and `Error`.
- When should you create a custom exception?
- What is the difference between `throw` and `throws`?
- How do `try`, `catch`, and `finally` work?
- In what situations might `finally` not run?
- What is try-with-resources, and what does `AutoCloseable` provide?
- What are suppressed exceptions?
- How should exceptions be handled at application boundaries?
- Why is catching and ignoring a broad exception type dangerous?
- How do you preserve the original cause when wrapping an exception?

### Lambdas, streams, and functional programming

- What is a functional interface?
- What are lambda expressions and method references?
- What are common built-in functional interfaces such as `Predicate`, `Function`, and `Consumer`?
- What is the difference between `map()` and `flatMap()`?
- What does it mean that stream operations are lazy?
- What are intermediate and terminal stream operations?
- Compare `reduce()` and `collect()`.
- When should you use primitive streams such as `IntStream`?
- What are collectors, and how would you group or partition data?
- What are the risks of side effects in stream pipelines?
- When are parallel streams appropriate, and what are their trade-offs?
- How does `Optional` fit into stream processing?
- How would you handle checked exceptions when working with lambdas?

### Concurrency and multithreading

- What is the difference between a process and a thread?
- What is a race condition? What is a data race?
- What does thread safety mean?
- What does `synchronized` guarantee, and what does it not guarantee?
- What is a monitor lock?
- What does `volatile` guarantee? What does it not guarantee?
- What is the Java Memory Model?
- What is a happens-before relationship?
- What are atomic classes, and how does compare-and-set work?
- What is the ABA problem?
- Compare `synchronized`, `ReentrantLock`, and atomic variables.
- What are deadlock, livelock, and starvation?
- What conditions are required for deadlock?
- How can you detect or prevent deadlocks?
- What are `wait()`, `notify()`, and `notifyAll()`? Which lock must be held?
- Why should condition waits generally use a loop?
- What is the difference between `sleep()` and `wait()`?
- What is interruption, and how should code respond to an interrupt?
- What is an `ExecutorService`? Why use a thread pool?
- How do you choose thread-pool size and queue capacity?
- What are `Callable`, `Future`, and `CompletableFuture`?
- How do you combine, chain, and handle failures in `CompletableFuture`?
- What is a concurrent collection? When would you use `BlockingQueue`?
- What are semaphores, latches, and barriers?
- What are virtual threads, and when are they useful?
- How do virtual threads differ from platform threads?
- What problems can arise from blocking calls or thread-local state?

### JVM, memory, and garbage collection

- What are the main JVM runtime memory areas?
- What is the difference between stack and heap memory?
- What is garbage collection, and how is an object considered reachable?
- What causes a memory leak in a garbage-collected language?
- What is the difference between `OutOfMemoryError` and `StackOverflowError`?
- What is class loading, and what are the main class-loader stages?
- What is parent delegation in class loading?
- What is JIT compilation?
- What are GC pauses, and how can they affect latency?
- How would you investigate high heap usage or frequent garbage collection?
- How would you investigate high CPU in a Java service?
- What information can a thread dump or heap dump provide?
- What are common JVM metrics to monitor in production?

### Modern Java and coding discussions

- Which Java language features from Java 8 do you use most?
- What are records, and when are they a good fit?
- What are sealed classes?
- What are switch expressions and pattern matching?
- What are text blocks?
- How would you implement a thread-safe singleton?
- How would you implement an LRU cache?
- How would you find duplicates or frequency counts in a collection?
- How would you process a large file without loading it entirely into memory?
- How would you design a bounded producer-consumer pipeline?

## 2. Spring and Spring Boot

### Spring Core, IoC, and dependency injection

- What problem does the Spring Framework solve?
- What is inversion of control (IoC)?
- What is dependency injection (DI), and how is it related to IoC?
- What is a Spring container and what does it manage?
- What is a bean? How is a bean definition different from a bean instance?
- What are the differences among `BeanFactory` and `ApplicationContext`?
- What are common ways to declare a bean?
- What do `@Component`, `@Service`, `@Repository`, and `@Controller` indicate?
- What are the differences between constructor, setter, and field injection?
- Why is constructor injection often preferred?
- How does component scanning work?
- What happens when multiple beans match an injection point?
- What do `@Primary` and `@Qualifier` do?
- What are bean scopes? Explain singleton and prototype scopes.
- Is a Spring singleton bean thread-safe by default?
- What is a circular dependency, and how can it be resolved?
- What are bean lifecycle callbacks and post-processors?
- What is the difference between `@Bean` and `@Component`?
- How does Spring create proxies, and what are JDK and class-based proxies?
- What is aspect-oriented programming (AOP)? Give a use case.

### Spring Boot and configuration

- What does Spring Boot add on top of Spring?
- What does `@SpringBootApplication` combine?
- What is auto-configuration, and how does conditional configuration work?
- What are starter dependencies?
- How does Spring Boot determine which auto-configurations to apply?
- How do you override or exclude an auto-configuration?
- How do application properties and YAML configuration work?
- How do profiles work, and how do you activate a profile?
- How should secrets and environment-specific settings be managed?
- What is the difference between `@Value` and `@ConfigurationProperties`?
- How do you validate configuration properties?
- What is the embedded server, and how do you configure its port or thread pools?
- What is Spring Boot Actuator used for?
- How do you expose health, metrics, and info endpoints safely?
- What happens during `SpringApplication.run()` at a high level?

### Spring MVC and REST APIs

- What is the Spring MVC request lifecycle?
- What roles do `DispatcherServlet`, handler mappings, and controllers play?
- What is the difference between `@Controller` and `@RestController`?
- What do `@RequestMapping`, `@GetMapping`, and `@PostMapping` do?
- How do path variables, query parameters, headers, and request bodies differ?
- How does Spring convert JSON request and response bodies?
- What is content negotiation?
- How do you validate a request using Bean Validation and `@Valid`?
- What is the difference between `@Valid` and `@Validated`?
- How do you handle exceptions consistently with `@ControllerAdvice`?
- How do you choose appropriate HTTP status codes?
- How would you design pagination, sorting, filtering, and versioning for an API?
- What makes an operation idempotent? How would you support idempotent POST requests?
- How do you handle CORS?
- What are common REST API security and input-validation concerns?
- How would you avoid exposing persistence entities directly from a controller?
- How would you document an API contract?

### Transactions, JPA, and persistence

- What does `@Transactional` do?
- Where should transaction boundaries usually be placed?
- What are transaction propagation modes?
- What are transaction isolation levels?
- What are the default rollback rules in Spring transactions?
- Why can self-invocation bypass proxy-based transaction behavior?
- What is the persistence context?
- What is the difference between transient, managed, detached, and removed entities?
- What is dirty checking?
- What is the difference between `flush()` and transaction commit?
- What do `persist()` and `merge()` mean in JPA?
- What are lazy and eager fetching? What are their trade-offs?
- What is the N+1 query problem, and how can you detect and address it?
- What are entity relationships and owning sides?
- What are cascade operations and orphan removal?
- How do pagination and sorting work in Spring Data JPA?
- What are projections and when are they useful?
- How do pessimistic and optimistic locking differ?
- What is a database index, and how can query plans help diagnose performance?
- How would you prevent lost updates or overselling inventory?
- What is the Open Session in View pattern, and what trade-offs does it introduce?
- How do you make a multi-step database operation atomic?

### Spring Security

- What are authentication and authorization?
- What is the Spring Security filter chain?
- How does a request reach authentication and authorization checks?
- What are `SecurityFilterChain`, `AuthenticationManager`, and `AuthenticationProvider`?
- How do roles and authorities differ?
- How would you secure a stateless REST API?
- What is a JWT, and what is encoded versus signed in it?
- How do access and refresh tokens differ?
- How should password credentials be stored?
- What are CSRF and CORS, and how do they differ?
- What is method-level security?
- How would you implement authorization based on user ownership or permissions?
- How do you prevent secrets or tokens from leaking into logs?
- What are common security risks in a Spring web application?

### Spring microservices and messaging

- When would you choose a modular monolith versus microservices?
- How do services communicate synchronously and asynchronously?
- What are service discovery and an API gateway?
- How do timeouts, retries, circuit breakers, and bulkheads work together?
- Why should retries use limits and backoff?
- How do you avoid retrying non-idempotent operations unsafely?
- What is a message broker, and when is asynchronous messaging useful?
- What are at-most-once, at-least-once, and exactly-once delivery claims?
- How do you handle duplicate message delivery?
- What are the transactional outbox and inbox patterns?
- What is a Saga, and how do choreography and orchestration differ?
- How do you handle ordering, poison messages, and dead-letter queues?
- How do you manage configuration and secrets across services?
- How do you observe and trace a request across multiple services?

## 3. System Design

### Interview approach and requirements

- How do you structure your approach to a system design interview?
- What questions do you ask before proposing an architecture?
- How do functional and non-functional requirements differ?
- How do you clarify availability, latency, consistency, durability, and security goals?
- How do you estimate requests per second, storage, and bandwidth?
- How do average traffic and peak traffic affect the design?
- How do you identify the most important bottleneck?
- How do you explain trade-offs and revise a design when requirements change?

### APIs, data, and architecture

- How would you design a versioned REST API?
- What makes an API idempotent, and how would you implement an idempotency key?
- How do you choose a relational database versus a NoSQL database?
- How do you model entities, relationships, and access patterns?
- How do indexes improve reads, and what costs do they add?
- What are database replication and read replicas?
- What are partitioning and sharding, and how do they differ?
- How do you choose a shard key?
- What are the risks of hot partitions and uneven data distribution?
- How do you scale a stateless application horizontally?
- What belongs in a cache, and how do you choose a cache strategy?
- Compare cache-aside, write-through, and write-behind patterns.
- How do you handle cache invalidation, stale data, and cache stampedes?
- When should data be stored in object storage instead of a database?
- How would you use a CDN?

### Distributed systems, consistency, and resilience

- What is the CAP theorem, and what does it mean during a network partition?
- What is the difference between strong and eventual consistency?
- What is read-your-writes consistency?
- What is consensus, and where might a system need it?
- How do you design for partial failure?
- What are timeouts, retries, exponential backoff, and jitter?
- What is a circuit breaker? What problem does a bulkhead solve?
- How do you prevent cascading failures?
- What is a distributed transaction? What alternatives are commonly used?
- How do Saga and transactional outbox patterns help with cross-service workflows?
- How do you make event consumers idempotent?
- How do you handle duplicate, delayed, or out-of-order events?
- What is backpressure, and why does it matter?
- How do you handle rate limiting and traffic spikes?
- How would you design graceful degradation?

### Security, observability, and operations

- How would you authenticate and authorize requests in a distributed system?
- How do you protect sensitive data in transit and at rest?
- How do you manage secrets and rotate credentials?
- How do you prevent abuse with rate limits and quotas?
- What are logs, metrics, and traces each useful for?
- What are the differences between a trace ID, span ID, and correlation ID?
- What service-level indicators and objectives would you define?
- How would you monitor latency, errors, traffic, and saturation?
- How do you deploy a service with minimal downtime?
- How do health checks, readiness checks, and graceful shutdown support reliability?
- How do you approach disaster recovery, backups, and recovery objectives?

### Common design exercises

For each exercise, clarify requirements, estimate scale, define APIs and data, sketch the read/write paths, discuss failure modes, and explain trade-offs.

- Design a URL shortener.
- Design a rate limiter.
- Design a notification delivery system.
- Design a chat or real-time messaging system.
- Design a social media news feed.
- Design a file storage and sharing service.
- Design a video upload and streaming platform.
- Design an e-commerce order and inventory system.
- Design a payment processing system.
- Design a food delivery platform.
- Design a ride booking service.
- Design a search or autocomplete service.
- Design a logging and metrics ingestion platform.
- Design a ticket booking system with limited inventory.
- Design a distributed task scheduler.
- Design an analytics event pipeline.

### System design follow-up prompts

- What is the expected read-to-write ratio, and how would a different ratio change the design?
- What happens when the cache, database, broker, or a service instance fails?
- How do you prevent double booking or duplicate payment?
- How do you handle a sudden tenfold traffic increase?
- Which component is the first likely bottleneck, and how would you verify it?
- What data can be stale, and for how long?
- How do you migrate the schema without downtime?
- How do you reprocess events safely?
- How would you partition or shard the data as it grows?
- What would you simplify for an initial version, and what would trigger the next scaling step?

## 4. Project and behavioral questions

- Walk me through a backend project you built or maintained.
- What was your specific contribution and what decisions did you make?
- Describe a difficult production issue and how you found its root cause.
- Describe a performance problem you investigated.
- How did you handle a database or concurrency problem?
- What trade-off would you change if you redesigned the project today?
- How do you approach code review and technical disagreements?
- How do you prioritize incidents and competing work?
- Tell me about a mistake and what you learned from it.
- How do you explain a technical decision to a non-technical stakeholder?

## 5. Final practice checklist

For each answer, try to include:

1. A direct answer to the question.
2. The mechanism or reasoning behind it.
3. A concrete example from code or a system.
4. A limitation, failure mode, or trade-off when relevant.

This is a comprehensive study checklist, not a claim that every possible interview question is included. Tailor it to the job description, Java version, Spring stack, and your own project experience.
