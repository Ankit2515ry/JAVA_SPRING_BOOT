# Phase 1: Modern Core Java & JVM Mechanics (Complete Revision Notes)

> **Target Stack:** Java 25 LTS (or Java 21 LTS) | **Background Context:** Transitioning from C++ Competitive Programming to Production Java Backend Engineering

---

## Module 1.1: JVM Execution Pipeline & Memory Model

### 1. Compilation & Runtime Pipeline (C++ vs. Java)
* **C++ (AOT — Ahead-of-Time Compilation):** `.cpp` $\rightarrow$ `g++` $\rightarrow$ OS-specific native machine binary $\rightarrow$ runs at peak speed from millisecond zero.
* **Java (Bytecode + JIT Compilation):** `.java` $\rightarrow$ `javac` (Java Compiler) $\rightarrow$ platform-independent **Bytecode** (`.class`) $\rightarrow$ **JVM (Java Virtual Machine)** starts by interpreting bytecode, then the **JIT (Just-In-Time) Compiler** boosts performance by identifying frequently executed sections of code ("hot spots") and compiling them directly into native machine code at runtime.
* **Backend Implication:** Unlike a CP binary, a Java web service experiences a brief **warm-up phase** right after deployment before the JIT compiler finishes optimizing hot endpoints.

### 2. Stack vs. Heap Memory & C++ Differences
* **Stack (Per-Thread):** Stores method call frames, local primitive variables, and object reference addresses. Automatically reclaimed when a method returns.
* **Heap (Shared Across All Threads):** Stores every object created with `new`, arrays, and string literals. Reclaimed asynchronously by the **Garbage Collector (G1 / ZGC)**.

| Feature | C++ | Java |
| :--- | :--- | :--- |
| **Object Allocation** | Stack (`User u;`) or Heap (`new User()`) | Always on the **Heap** |
| **Memory Management** | Manual (`delete`) or RAII (`unique_ptr`) | Automatic **Garbage Collection (GC)** |
| **Class Structure** | Split `.h` / `.cpp` files, ends with `};` | Single `.java` file, no `;` after `}`, every class implicitly extends `Object` |
| **Primitives** | `int`, `long`, `double`, `bool`, etc. | 8 primitives: `byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean` (cannot be `null`) |
| **Wrapper Classes** | N/A | Heap object twins: `Integer`, `Long`, `Double`, `Boolean` (nullable, required for Generics) |

### 3. Strictly Pass-by-Value (The #1 C++ Trap)
* Java has **no pass-by-reference (`&`)**. Every argument—primitive or object reference—is **copied** onto the called method's stack frame.
* When you pass an object variable to a method, Java does **not** pass the actual Heap object; it copies the **memory address (reference)** pointing to that object (equivalent to passing a `User*` pointer by value in C++ without pointer arithmetic).

#### Real-World Analogy (House & Photocopy)
Think of the **Heap object** as a house, and the **reference variable** as a piece of paper with the house's address written on it:
1. **Passing to a method:** You photocopy the paper and hand the copy to a friend.
2. **Mutating a field (`mutateField`):** Your friend reads the address, drives to the house, and paints the front door red. When you go home, your door is red.
3. **Reassigning the reference (`reassignReference`):** Your friend crosses out your address on *their photocopy* and writes down a brand-new address. Your original piece of paper still has your house's address on it.

```java
class User {
    String name;
    User(String name) { this.name = name; }
}

public class PassByValueExample {
    // 2. Copies address 0x100 -> follows it to the SAME Heap object -> caller sees mutation
    static void mutateField(User u) {
        u.name = "Updated";
    }

    // 3. Copies address 0x100 -> creates new object at 0x200 -> updates ONLY local stack copy
    static void reassignReference(User u) {
        u = new User("Brand New");
    }

    public static void main(String[] args) {
        // 1. Heap: User("Original") at 0x100 | Stack (main): user = 0x100
        User user = new User("Original");

        mutateField(user);
        System.out.println(user.name); // "Updated"

        reassignReference(user);
        System.out.println(user.name); // Still "Updated" (main's user still holds 0x100)
    }
}
```

### 4. Strings, `==` vs. `.equals()`, `IntegerCache` & Money
* **`String` Immutability:** `String` objects cannot be modified once created. Concatenating with `+` inside loops creates $O(N^2)$ garbage; always use **`StringBuilder`** inside loops.
* **Reference (`==`) vs. Value (`.equals()`):** `==` checks whether two stack references point to the exact same Heap address. Always compare object values with `.equals()` or `Objects.equals(a, b)`.
* **Null-Safe Constant Comparison:** Put known literals first (`"PAID".equals(status)`) so a `null` variable never throws `NullPointerException`.
* **`IntegerCache` Trap:** Autoboxing (`Integer.valueOf(x)`) caches objects only in the range **`-128` to `127`**. Outside this range, `==` returns `false` for equal numbers because two distinct Heap objects are created.
* **Money Representation:** Never use `double` or `float` for currency (`0.1 + 0.2 = 0.30000000000000004` in IEEE 754). Store money as **`long` minor units** (cents/paise) or **`BigDecimal`**.

```java
import java.util.Objects;

public class EqualityAndCachingExample {
    public static void main(String[] args) {
        // 1. IntegerCache (-128 to 127)
        Integer a = 100, b = 100;
        Integer x = 200, y = 200;
        System.out.println(a == b);      // true  (same cached instance)
        System.out.println(x == y);      // false (two separate Heap objects!)
        System.out.println(x.equals(y)); // true  (compares underlying int values)

        // 2. String Pool vs. explicit Heap String
        String s1 = "PAID";
        String s2 = new String("PAID");
        System.out.println(s1 == s2);             // false (different Heap addresses)
        System.out.println("PAID".equals(s2));    // true  (null-safe value check)
        System.out.println(Objects.equals(s1, s2)); // true

        // 3. StringBuilder for O(N) loop concatenation
        StringBuilder sb = new StringBuilder();
        for (int i = 1; i <= 3; i++) {
            sb.append("Item-").append(i).append("\n");
        }
        System.out.print(sb.toString());
    }
}
```

---

## Module 1.2: Enterprise OOP, DTOs, Interfaces & Java Records

### 1. Access Modifiers & `final`
* `private`: Same class only (default for **all fields**).
* *(package-private / no keyword)*: Same package only (module-internal helpers).
* `protected`: Same package + subclasses.
* `public`: Public contracts, constructors, and entry points.
* **`final` Keyword:** Locks the variable/field reference after initialization. Note: `final List<String> list` prevents reassigning `list`, but does **not** make the list's contents immutable unless created with `List.of(...)` or `List.copyOf(...)`.

### 2. `interface` vs. `abstract class`

| Feature | `interface` | `abstract class` |
| :--- | :--- | :--- |
| **Instance Fields (State)** | No (only `public static final` constants) | Yes (mutable or immutable fields) |
| **Constructors** | No | Yes |
| **Inheritance** | Multiple (`class A implements B, C`) | Single (`class A extends B`) |
| **Backend Role** | **Behavioral contracts** (`PaymentGateway`, `UserRepository`) | Shared state/base logic across tightly coupled types |

### 3. Composition Over Inheritance (Constructor Injection)
* Depend on **interfaces**, never concrete implementations, and inject dependencies via `private final` constructor fields. This enables effortless mocking in unit tests and swapping implementations without touching business logic.

### 4. DTOs (Data Transfer Objects) vs. Database Entities
**DTO** stands for **Data Transfer Object**—a simple design pattern used to pass data between layers of an application (such as from a backend API to a frontend client) without exposing internal database structures or business logic.

* **Security & Privacy:** Hides sensitive database columns (like `passwordHash` or internal audit metadata) from API responses.
* **Performance:** Reduces JSON payload size by sending only the fields the client needs.
* **Decoupling:** Lets you refactor internal database tables without breaking public API contracts.
* **Validation:** Acts as a clean boundary to validate incoming request payloads before touching business logic.

| Feature | Database Entity | DTO |
| :--- | :--- | :--- |
| **Purpose** | Represents a database table | Carries data over a network or between layers |
| **Annotations** | Contains persistence annotations (`@Entity`, `@Table`) | Contains validation/JSON annotations only |
| **Mutability** | Often mutable (requires setters for ORMs like Hibernate) | Immutable (uses Java `record` or `final` fields) |
| **Visibility** | Internal to the persistence/service layer | Exposed in Controllers and external APIs |

### 5. Java `record` (Immutable Data Carriers)
Introduced permanently in Java 16, `record` is a concise class type designed specifically to hold immutable data without boilerplate:
* **Auto-generated by compiler:** `private final` fields, a public canonical constructor, accessor methods named directly after fields (`user.name()`, no `get` prefix), `equals()`, `hashCode()`, and `toString()`.
* **Compact Constructors:** Validate or normalize inputs without rewriting field assignments (`public User { ... }`).
* **Rules & Restrictions:** Records are implicitly `final` and extend `java.lang.Record` (cannot extend other classes, though they can implement interfaces). All instance state must be declared in the record header (only `static` fields and instance methods are allowed inside the body).
* **Best Use Cases:** API Request/Response **DTOs**, **Map keys**, domain events, and multiple return values. *(Do **not** use for mutable JPA/Hibernate entities.)*

```java
import java.time.LocalDateTime;

public class CompositionDtoAndRecordExample {

    // Internal Database Entity (mutable, contains sensitive fields—never expose directly)
    static class UserEntity {
        private Long id;
        private String username;
        private String passwordHash; // Must stay hidden from API responses
        private LocalDateTime createdAt;
    }

    // Public Response DTO (clean, immutable 1-line record)
    record UserDTO(String username) {}

    // Request DTO with Compact Constructor validation
    record PaymentRequest(String orderId, long amountInCents) {
        PaymentRequest {
            if (orderId == null || orderId.isBlank()) {
                throw new IllegalArgumentException("orderId cannot be blank");
            }
            if (amountInCents <= 0) {
                throw new IllegalArgumentException("amountInCents must be > 0");
            }
        }
    }

    // Behavioral contract
    interface PaymentGateway {
        boolean charge(PaymentRequest request);
    }

    static class UpiGateway implements PaymentGateway {
        @Override
        public boolean charge(PaymentRequest request) {
            return request.amountInCents() <= 10_000_000L;
        }
    }

    // Composition + Constructor Injection
    static class CheckoutService {
        private final PaymentGateway gateway;

        CheckoutService(PaymentGateway gateway) {
            if (gateway == null) throw new IllegalArgumentException("gateway required");
            this.gateway = gateway;
        }

        String checkout(PaymentRequest request) {
            return gateway.charge(request) ? "PAID" : "FAILED";
        }
    }

    public static void main(String[] args) {
        CheckoutService service = new CheckoutService(new UpiGateway());
        System.out.println(service.checkout(new PaymentRequest("ORD-1", 50_000L))); // PAID
    }
}
```

---

## Module 1.3: Collections, `HashMap` Internals & `equals`/`hashCode`

### 1. C++ STL to Java Collections Mapping
* Always declare variables using the **interface** (`List`, `Set`, `Map`) on the left and the concrete implementation on the right.

| C++ STL | Java Interface | Implementation | Complexity & Notes |
| :--- | :--- | :--- | :--- |
| `std::vector<T>` | `List<T>` | `ArrayList<T>` | Dynamic `Object[]`; amortized $O(1)$ append, $O(1)$ random access |
| `std::deque<T>` / `stack` | `Deque<T>` | `ArrayDeque<T>` | Circular array; faster than `LinkedList` due to CPU cache locality |
| `std::unordered_set<T>` | `Set<T>` | `HashSet<T>` | Backed by `HashMap`; $O(1)$ average lookup |
| `std::set<T>` | `Set<T>` | `TreeSet<T>` | Red-Black Tree; $O(\log n)$ sorted operations |
| `std::unordered_map<K,V>` | `Map<K, V>` | `HashMap<K, V>` | $O(1)$ average lookup; relies on `hashCode()` + `equals()` |
| `std::map<K,V>` | `Map<K, V>` | `TreeMap<K, V>` | Red-Black Tree; $O(\log n)$ sorted by keys |
| `std::priority_queue<T>` | `Queue<T>` | `PriorityQueue<T>` | **Min-heap by default** (opposite of C++ max-heap) |

### 2. Unmodifiable Collections & Defensive Copying (`List.of`, `Set.of`, `Map.of`, `List.copyOf`)
* **Strict Rules:** Unmodifiable collections throw `UnsupportedOperationException` on `.add()`/`.remove()`/`.set()`, and throw `NullPointerException` if any element, key, or value is `null`.
* **`Collections.unmodifiableList(list)` vs. `List.copyOf(list)`:**
  * `Collections.unmodifiableList(list)` only wraps the original list in a read-only view—if the caller modifies their original `ArrayList`, your service's list still changes!
  * `List.copyOf(list)` creates an **independent, locked snapshot** so external mutations cannot corrupt your service's internal state.

```java
import java.util.ArrayList;
import java.util.List;

// ❌ VULNERABLE: Shares the caller's mutable list reference directly
class UnsafeOrderService {
    private final List<String> allowedItems;
    UnsafeOrderService(List<String> items) { this.allowedItems = items; }
    List<String> getAllowedItems() { return allowedItems; }
}

// ✅ SAFE: Creates an independent, unmodifiable defensive snapshot
class SafeOrderService {
    private final List<String> allowedItems;
    SafeOrderService(List<String> items) { this.allowedItems = List.copyOf(items); }
    List<String> getAllowedItems() { return allowedItems; }
}

public class DefensiveCopyDemo {
    public static void main(String[] args) {
        List<String> initialItems = new ArrayList<>();
        initialItems.add("Laptop");
        initialItems.add("Mouse");

        UnsafeOrderService unsafe = new UnsafeOrderService(initialItems);
        SafeOrderService safe = new SafeOrderService(initialItems);

        // Caller mutates their original list AFTER constructing both services
        initialItems.add("HackedItem");

        System.out.println("Unsafe service: " + unsafe.getAllowedItems()); // [Laptop, Mouse, HackedItem]
        System.out.println("Safe service:   " + safe.getAllowedItems());   // [Laptop, Mouse]
        // safe.getAllowedItems().add("Keyboard"); // Throws UnsupportedOperationException
    }
}
```

### 3. Inside `HashMap`: Buckets, Collisions & Treeification
1. **Bucket Array (`Node<K, V>[] table`):** Lazily initialized with capacity `16` (`DEFAULT_INITIAL_CAPACITY = 16`) and load factor `0.75`. Once `16 * 0.75 = 12` entries are reached, the array doubles (`32`, `64`, `128`, ...) and re-hashes keys.
2. **3-Step Bucket Indexing:**
   * Computes `key.hashCode()`.
   * **Scrambles high bits:** `(h = key.hashCode()) ^ (h >>> 16)` so upper bits still affect bucket selection when the array is small.
   * **Bitwise index:** `(table.length - 1) & hash` (faster than modulo `%` because `table.length` is always a power of 2).
3. **Collisions & Linked Lists ($O(n)$):** Keys landing in the same bucket chain together via `.next` pointers into a singly linked list (e.g., `"FB"` and `"Ea"` both have `hashCode() == 2236`). Lookup scans the chain using `.equals()`.
4. **Java 8+ Treeification ($O(\log n)$):** To defend against HashDoS attacks, when a single bucket reaches **8+ nodes** (`TREEIFY_THRESHOLD = 8`) **AND** total table capacity is **at least 64** (`MIN_TREEIFY_CAPACITY = 64`), the bucket converts from a Linked List into a balanced **Red-Black Tree** (`TreeNode`), bounding worst-case lookup to $O(\log n)$. *(If entries are later deleted down to `UNTREEIFY_THRESHOLD = 6`, it converts back into a Linked List to save memory.)*

```java
import java.util.HashMap;
import java.util.Map;

class CollidingKey {
    private final int id;
    CollidingKey(int id) { this.id = id; }

    @Override
    public int hashCode() {
        return 1; // Deliberately forces ALL keys into the exact same bucket
    }

    @Override
    public boolean equals(Object o) {
        return (o instanceof CollidingKey other) && this.id == other.id;
    }
}

public class HashMapInternalsDemo {
    public static void main(String[] args) {
        // Start at capacity 64 so HashMap treeifies instead of resizing
        Map<CollidingKey, String> map = new HashMap<>(64);

        for (int i = 1; i <= 10; i++) {
            map.put(new CollidingKey(i), "Value-" + i);
            if (i < 8) {
                System.out.println("Inserted " + i + " -> Linked List node");
            } else if (i == 8) {
                System.out.println("Inserted " + i + " -> Threshold hit! Bucket converts to Red-Black Tree");
            } else {
                System.out.println("Inserted " + i + " -> Stored in Red-Black Tree O(log n)");
            }
        }
        System.out.println("Fetched: " + map.get(new CollidingKey(9)));
    }
}
```

### 4. The `equals()` and `hashCode()` Contract
* **Rule:** If `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` **must** be `true`.
* **Trap 1:** Overriding `equals()` without `hashCode()` causes equal keys to hash to different buckets, making `map.get(key)` return `null`.
* **Trap 2:** Mutating a key object after inserting it into a `HashMap` strands the entry in its old bucket.
* **Fix:** Always use immutable **`record`** types as `HashMap` keys and `HashSet` elements.

### 5. Idiomatic `Map` Operations & Safe Sorting
* Use `map.merge(key, 1, Integer::sum)` for counters and `map.getOrDefault(key, 0)` for safe lookups.
* Use `Map.Entry<K, V>` and `Map.entry(k, v)` when copying map pairs into a sortable `List>`.
* Use `Comparator.comparingInt(...)` / `Comparator.comparingLong(...)` instead of `(a, b) -> a - b` to prevent integer overflow.

```java
import java.util.*;

public class CollectionsAndMapExample {
    record EndpointKey(String tenantId, String path) {}

    public static void main(String[] args) {
        Map<EndpointKey, Integer> hits = new HashMap<>();

        // Atomic-style counter upsert using Map.merge
        hits.merge(new EndpointKey("tenant-b", "/orders"), 2, Integer::sum);
        hits.merge(new EndpointKey("tenant-a", "/orders"), 2, Integer::sum);
        hits.merge(new EndpointKey("tenant-c", "/pay"), 5, Integer::sum);

        // Defensive immutable entry snapshot sorted by hits DESC, then tenantId ASC
        List> leaderboard = new ArrayList<>();
        for (var e : hits.entrySet()) {
            leaderboard.add(Map.entry(e.getKey(), e.getValue()));
        }

        leaderboard.sort(
            Comparator.comparingInt(Map.Entry<EndpointKey, Integer>::getValue)
                      .reversed()
                      .thenComparing(e -> e.getKey().tenantId())
        );

        leaderboard.forEach(e -> System.out.println(e.getKey() + " -> " + e.getValue()));
    }
}
```

---

## Module 1.4: Java Streams, `Optional` & Exception Design

### 1. Java Streams API (3-Stage Pipeline & 3 Golden Rules)
Every stream pipeline has three distinct stages:
1. **Source (`orders.stream()`):** Turns a collection or array into a stream without modifying the original data.
2. **Lazy Intermediate Ops (`.filter()`, `.map()`, `.sorted()`, `.distinct()`):** Do zero work until a terminal operation runs; Java fuses steps together for efficiency.
3. **Eager Terminal Op (`.toList()`, `.collect()`, `.findFirst()`, `.anyMatch()`, `.count()`):** Triggers execution and closes the stream.

#### Three Golden Rules of Streams
1. **Single-Use:** Reusing a stream after a terminal operation throws `IllegalStateException`.
2. **Side-Effect-Free Lambdas:** Never mutate external lists or maps inside `.map()` or `.filter()`.
3. **Know When to Use a Standard `for-each` Loop:** Use a classic loop when you need an **early `return`** from the enclosing method or when handling **checked exceptions** (like `IOException`).

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.*;
import java.util.stream.Collectors;

public class StreamRulesAndAggregationDemo {
    record Order(String id, String customerId, String status, long amountInCents) {}

    // Rule 3: Standard for-each loop is cleaner for early method return + checked IOException
    static String findSecretFile(List<Path> paths) throws IOException {
        for (Path path : paths) {
            String content = Files.readString(path);
            if (content.contains("SECRET_KEY")) {
                return content; // Exits the enclosing method immediately
            }
        }
        return null;
    }

    public static void main(String[] args) {
        List<Order> orders = List.of(
            new Order("O-1", "C-1", "PAID", 4000),
            new Order("O-2", "C-1", "PAID", 2500),
            new Order("O-3", "C-2", "CANCELLED", 9000)
        );

        // 3-Stage Pipeline: Source -> Lazy Filter/Sort/Map -> Eager toList()
        List<String> paidIds = orders.stream()
            .filter(o -> "PAID".equals(o.status()))
            .sorted(Comparator.comparingLong(Order::amountInCents).reversed())
            .map(Order::id)
            .toList(); // ["O-1", "O-2"]

        // SQL GROUP BY customerId, SUM(amountInCents) WHERE status = 'PAID'
        Map<String, Long> paidSpendByCustomer = orders.stream()
            .filter(o -> "PAID".equals(o.status()))
            .collect(Collectors.groupingBy(
                Order::customerId,
                Collectors.summingLong(Order::amountInCents)
            )); // {C-1=6500}

        System.out.println("Paid IDs: " + paidIds);
        System.out.println("Spend by customer: " + paidSpendByCustomer);
    }
}
```

### 2. `Optional<T>` (Null Safety at API Boundaries)
* **Where to Use:** Strictly as a **method return type** (e.g., repository lookups) so callers cannot ignore the "not found" case.
* **Where to Avoid:** Never use `Optional` as a class field (not `Serializable`, adds memory overhead) or as a method parameter (forces callers to wrap arguments and still allows `null`).
* **Ternary Return Pattern:**
  `return id == 1 ? Optional.of("alice@example.com") : Optional.empty();`
  Checks `id == 1`; if true, wraps `"alice@example.com"` inside `Optional.of(...)`; if false, returns `Optional.empty()` instead of `null`.
* **`.orElse(fallback())` vs. `.orElseGet(() -> fallback())`:**
  * `.orElse(...)` is **eager**—Java evaluates the argument inside `.orElse(...)` *even when the `Optional` already contains a value*. Use only for constants.
  * `.orElseGet(() -> ...)` is **lazy**—the lambda runs *only* when the `Optional` is empty. Always use for DB/network fallbacks.

```java
import java.util.Optional;

public class OptionalDemo {
    static Optional<String> findEmailById(long id) {
        return id == 1 ? Optional.of("alice@example.com") : Optional.empty();
    }

    static String queryFallbackFromDb() {
        System.out.println("  [EXPENSIVE CALL] Querying database...");
        return "default@example.com";
    }

    public static void main(String[] args) {
        Optional<String> present = findEmailById(1L);

        // TRAP: .orElse() STILL executes queryFallbackFromDb() even though value is present!
        String r1 = present.orElse(queryFallbackFromDb());

        // SAFE: .orElseGet() skips queryFallbackFromDb() completely when value is present
        String r2 = present.orElseGet(() -> queryFallbackFromDb());

        // REQUIRED VALUE: .orElseThrow() fails fast when empty
        String r3 = findEmailById(99L).orElseThrow(
            () -> new IllegalArgumentException("User 99 not found")
        );
    }
}
```

### 3. Exception Hierarchy & Spring Boot Error Design
* `Throwable` splits into:
  1. **`Error` (Unchecked — Never Catch):** JVM failures (`OutOfMemoryError`, `StackOverflowError`).
  2. **Checked `Exception` (`IOException`, `SQLException`):** Compiler forces `try/catch` or `throws` in the method signature.
  3. **Unchecked `RuntimeException` (`IllegalArgumentException`, custom domain exceptions):** No mandatory `throws` clutter.
* **Spring Boot Best Practice:** Extend **`RuntimeException`** for business/domain errors because:
  1. Spring's `@Transactional` automatically rolls back database changes on `RuntimeException` (it commits on checked exceptions by default).
  2. `@RestControllerAdvice` can catch domain exceptions globally and map them cleanly to HTTP status codes (e.g., `404 Not Found`).

---

## Module 1.5: Generics, Sealed Types & Pattern Matching

### 1. Generics & Type Erasure (vs. C++ Templates)
* **C++ Templates:** Uses **monomorphization**—the compiler generates separate machine code for `vector<int>` and `vector<string>`.
* **Java Type Erasure:** Enforces `<T>` types at compile time, then **erases** type parameters to `Object` (or upper bound) in `.class` bytecode. At runtime, `List<String>` and `List<Integer>` are the exact same raw `List` class.
* **Illegal at Runtime:** `new T()`, `new T[10]`, and `obj instanceof List<String>` (use `obj instanceof List<?>`).

### 2. Invariance & PECS Wildcards
* **Invariance:** Even though `Integer` extends `Number`, `List<Integer>` is **not** a subtype of `List<Number>` (otherwise you could add `3.14` to an integer list).
* **PECS Rule (Producer `extends`, Consumer `super`):**
  * **`List<? extends T>` (Producer — Read-only):** Reads items as `T` (accepts `List<Integer>`, `List<Double>`, `List<Number>`). Cannot `.add()` items.
  * **`List<? super T>` (Consumer — Write-only):** Writes `T` items into a broader destination (accepts `List<Integer>`, `List<Number>`, `List<Object>`).

```java
import java.util.*;
import java.util.function.Predicate;

public class GenericsAndPecsDemo {
    // Type Erasure safe runtime check
    static void inspect(Object obj) {
        // if (obj instanceof List<String>) {} // ❌ COMPILE ERROR due to Type Erasure
        if (obj instanceof List<?> list) {     // ✅ Legal wildcard check
            System.out.println("List size: " + list.size());
        }
    }

    // PRODUCER (? extends Number): Safe to read as Number, cannot .add()
    static double sumAll(List<? extends Number> numbers) {
        double total = 0;
        for (Number n : numbers) {
            total += n.doubleValue();
        }
        // numbers.add(10); // ❌ COMPILE ERROR: Could be a List<Double>!
        return total;
    }

    // CONSUMER (? super Integer): Safe to write Integer into broader destination
    static <T> void copyMatching(
            List<? extends T> source,
            List<? super T> destination,
            Predicate<T> filter) {
        for (T item : source) {
            if (filter.test(item)) {
                destination.add(item);
            }
        }
    }

    public static void main(String[] args) {
        System.out.println(sumAll(List.of(10, 20)));    // 30.0
        System.out.println(sumAll(List.of(1.5, 2.5)));  // 4.0

        List<Integer> ints = List.of(10, 15, 20, 25);
        List<Number> numberBucket = new ArrayList<>();
        copyMatching(ints, numberBucket, n -> n % 10 == 0);
        System.out.println(numberBucket); // [10, 20]
    }
}
```

### 3. `sealed` Types & Exhaustive Pattern-Matching `switch`
* `sealed interface` + `permits` restricts implementations to a closed set of `record` variants.
* Pattern-matching `switch` expressions unpack record components inline and guarantee **compile-time exhaustiveness** without needing a `default` branch (if a new variant is added to `permits`, the compiler immediately flags every `switch` that misses it).

```java
public class SealedSwitchDemo {

    // 1. Closed domain hierarchy: ONLY these 3 records can implement ShipmentStatus
    sealed interface ShipmentStatus
        permits ShipmentStatus.InTransit, ShipmentStatus.FailedDelivery, ShipmentStatus.Delivered {

        record InTransit(String code, String hub) implements ShipmentStatus {}
        record FailedDelivery(String code, String reason, int attempts) implements ShipmentStatus {}
        record Delivered(String code, String recipient) implements ShipmentStatus {}
    }

    // 2. Exhaustive pattern-matching switch with inline record deconstruction
    static String describe(ShipmentStatus status) {
        return switch (status) {
            case ShipmentStatus.InTransit(String code, String hub) ->
                code + " in transit at " + hub;

            case ShipmentStatus.FailedDelivery(String code, String reason, int attempts) -> {
                String action = attempts < 3 ? "Retry allowed" : "Return to sender";
                yield code + " failed (" + reason + ") -> " + action;
            }

            case ShipmentStatus.Delivered(String code, String recipient) ->
                code + " delivered to " + recipient;
            // ✅ No 'default' branch needed—compiler verifies all permitted types are handled!
        };
    }

    public static void main(String[] args) {
        System.out.println(describe(new ShipmentStatus.InTransit("TRK-1", "Delhi Hub")));
        System.out.println(describe(new ShipmentStatus.FailedDelivery("TRK-2", "Closed", 2)));
        System.out.println(describe(new ShipmentStatus.Delivered("TRK-3", "Aarav")));
    }
}
```