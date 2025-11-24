# PA8 POGIL Activity - Day 1: Classes as First-Class Values

## CS351 Programming Languages - OBJ Language Exploration

**Instructions**: Work in groups of 2-4. Each person should run the code examples on their machine. Discuss your observations before answering questions. The recorder should document group answers, but everyone should understand the solutions.

---

Group Member 1: Ivan/Pilot
Group Member 2: Jacob/Recorder
Group Member 3:
Group Member 4:

## Part 1: Classes Are Values (20 minutes)

_Based on Lessons 1-3_

### Model 1A: First-Class Classes

Run the following in your OBJ REPL:

```obj
% Program A
define MyClass = class
    field x
end

define AnotherRef = MyClass
define obj1 = new MyClass
define obj2 = new AnotherRef
```

**Critical Thinking Questions:**

1. What type of value is `MyClass`? (Hint: try `MyClass` by itself in the REPL)
   <br>**MyClass is of type "class" of name "MyClass**

2. Can you assign a class to a variable? What does this tell you about classes in OBJ?
   <br>**You can assign a class to a variable**

3. Do `obj1` and `obj2` come from the same class definition? How can you verify this?
   <br>**No because obj1 is being defined as a new "Myclass" that's seperatre . You can verify this by checking into the parse tree.**

### Model 1B: Fields Are Instance-Specific

```obj
% Program B
define Counter = class
    field count
    method init = proc() {
        set count = 0;
        this
    }
    method increment = proc()
        set count = add1(count)
    method getCount = proc()
        count
end

define c1 = .<new Counter>init()
define c2 = .<new Counter>init()
.<c1>increment()
.<c1>increment()
.<c2>increment()
```

**Critical Thinking Questions:**

4. What values do `.<c1>getCount()` and `.<c2>getCount()` return?

<br>** `.<c1>getCount()` returns 1 and 2 while '.<c2>getCount()` only returns 1.**

5. Why are the counts different even though both objects come from the same class?
   <br>**The counts are different because c1 calls the increment method twice wheras c2 only calls it once.**

6. What does `count` refer to in the context of a method? (Without any prefix?)
   <br>\*\*

**Synthesis Question:**

7. In Python, you write `self.count`. In OBJ, you can write just `count` or `<this>count`. What's the key difference in how these languages handle object member access?
   <br>**The key difference is that Python is more explicit in regards to context whereas OBJ is more implicit and assumes the most common case.**

---

## Part 2: Methods and Constructors (20 minutes)

_Based on Lessons 3-4_

### Model 2A: No Special Constructor Syntax

```obj
% Program C
define Point = class
    field x
    field y

    method init = proc(xVal, yVal) {
        set x = xVal;
        set y = yVal;
        this  % Why return this?
    }

    method moveTo = proc(newX, newY) {
        set x = newX;
        set y = newY;
        this  % Again, why?
    }

    method getX = proc() x
    method getY = proc() y
end

% Compare these two approaches:
define p1 = new Point
.<p1>init(3, 4)

define p2 = .<new Point>init(5, 6)  % Method chaining!
```

**Critical Thinking Questions:**

8. What's the difference between how `p1` and `p2` are created?
   <br>**p1 seperates creation and initialization while p2 chains these two methods together in one line.**

9. Why do `init` and `moveTo` return `this`? What does this enable?
   <br>**They return 'this' because they both refer to the most recent instance.**

10. Try: `.<.<.<new Point>init(1,2)>moveTo(3,4)>getX()`. What programming pattern does this demonstrate?
    <br>**This represents method chaining**

### Model 2B: Understanding `<expr>member` Syntax

```obj
% Program D
define Calculator = class
    field result

    method init = proc() {
        set result = 0;
        this
    }

    method add = proc(n) {
        set result = +(result, n);
        this
    }

    method multiply = proc(n) {
        set result = *(result, n);
        this
    }

    method getResult = proc()
        result
end

define calc = .<new Calculator>init()

% Try different ways to access result:
.<calc>add(5)
.<calc>multiply(3)
define answer = .<calc>getResult()

% What about this?
define directAccess = <calc>result  % Does this work?
```

**Critical Thinking Questions:**

11. What's the difference between `.<calc>getResult()` and `<calc>result`?
    <br>**The difference is 'getResult' creates an object 'answer' for the result whereas 'result' just returns the result alone. 'getResult' is isolated to that method whereas 'result' is not**

12. When would you use `.<obj>method()` vs `<obj>field`?
    <br>**You would use method() when you want to compute a resutl whereas field would be used when you want to access data directly.**

**Synthesis Question:**

13. Design Pattern Recognition: The pattern of returning `this` from methods is called "fluent interface" or "method chaining". Name a real-world library or API that uses this pattern extensively.
    <br>**jQuerey and Pandas are libraries that use this pattern.**

---

## Part 3: Static Members (20 minutes)

_Based on Lessons 5-7_

### Model 3A: Static vs Instance

```obj
% Program E
define BankAccount = class
    static bankName = "First National OBJ"
    static totalAccounts = 0

    field accountNumber
    field balance

    method init = proc(initialDeposit) {
        set balance = initialDeposit;
        set <BankAccount>totalAccounts = add1(<BankAccount>totalAccounts);
        set accountNumber = <BankAccount>totalAccounts;
        this
    }

    method getBalance = proc() balance
    method getAccountNumber = proc() accountNumber
    method getBankName = proc() <BankAccount>bankName
end

define acc1 = .<new BankAccount>init(100)
define acc2 = .<new BankAccount>init(200)
define acc3 = .<new BankAccount>init(300)

.<acc1>getAccountNumber()  % 1
.<acc2>getAccountNumber()  % 2
.<acc3>getAccountNumber()  % 3

% Check the static counter:
<BankAccount>totalAccounts  % 3
```

**Critical Thinking Questions:**

14. What value does `<BankAccount>totalAccounts` have after creating three accounts?
    <br>**<BankAccount>totalAccounts has a value of 3.**

15. Each account has a unique `accountNumber`. How is this achieved using static members?
    <br>\*\*This is achieved

16. Can you access `bankName` through an object like `<acc1>bankName`? Try it. What happens?

### Model 3B: Static Inheritance

```obj
% Program F
define Vehicle = class
    static wheels = 0  % Default, to be overridden
    static manufacturer = "Generic Motors"

    field vin

    method init = proc(vinNumber) {
        set vin = vinNumber;
        this
    }

    method getWheels = proc() <myclass>wheels
    method getManufacturer = proc() <myclass>manufacturer
    method getVIN = proc() vin
end

define Car = class extends Vehicle
    static wheels = 4
end

define Motorcycle = class extends Vehicle
    static wheels = 2
    static manufacturer = "Speed Bikes Inc"
end

define myCar = .<new Car>init("CAR123")
define myBike = .<new Motorcycle>init("BIKE456")

.<myCar>getWheels()      % 4
.<myBike>getWheels()     % 2
.<myCar>getManufacturer()  % "Generic Motors"
.<myBike>getManufacturer() % "Speed Bikes Inc"
```

**Critical Thinking Questions:**

17. What does `<myclass>` refer to in the `getWheels` method?
    <br>**`<myclass>` in the getWheels method refers to the class of the current objects instance.
    For example, when you call `<myCar>`.getWheels, `<myclass>` refers to Car and returns 4.**

18. Why does `myCar` return 4 wheels and `myBike` return 2 wheels even though both use the same `getWheels` method?
    <br>\*\* `myCar` returns 4 wheels because when Car is defined, its static variable is set to 4 same as Bike just with 2.

19. What manufacturer does the Car show? Why?
    <br>\*\*It shows [71,101,110,101,114,105,99,32,77,111,116,111,114,115] because this is the ASCII representation of "Generic Motors".

**Synthesis Question:**

20. This is different from Java/C++ where static members are accessed via the class name. What advantage does `<myclass>` provide in inherited methods?

---

## Part 4: Basic Inheritance (20 minutes)

_Based on Lessons 6-8_

### Model 4A: Object Structure in Inheritance

```obj
% Program G
define Animal = class
    field name
    field age

    method init = proc(n, a) {
        set name = n;
        set age = a;
        this
    }

    method getName = proc() name
    method getAge = proc() age
end

define Dog = class extends Animal
    field breed

    method init = proc(n, a, b) {
        .<super>init(n, a);  % Call parent's init
        set breed = b;
        this
    }

    method getBreed = proc() breed
end

define myDog = .<new Dog>init("Buddy", 3, "Golden Retriever")

% Can we access parent fields through methods?
.<myDog>getName()    % "Buddy"
.<myDog>getAge()     % 3
.<myDog>getBreed()   % "Golden Retriever"

% Can we access fields directly?
<myDog>name    % "Buddy"
<myDog>age     % 3
<myDog>breed   % "Golden Retriever"
```

**Critical Thinking Questions:**

21. Draw a diagram showing the structure of the `myDog` object. What fields does it contain?

22. When Dog's `init` calls `.<super>init(n, a)`, what does `<super>` refer to?
    <br>**`<super>` refers to creating a new instace of whatever parent you define.**

23. Can Dog access Animal's fields through inheritance? How do you know?
    <br>**Dog can access Animal's field because the Dog.init method successfully calls `.<super>init(n, a)`, which executes Animal.init**

### Model 4B: Understanding Object Parts

```obj
% Program H
define A = class
    field x
    method init = proc() {
        set x = 1;
        this
    }
    method getX = proc() x
end

define B = class extends A
    field x  % Shadow parent's x!
    method init = proc() {
        .<super>init();
        set x = 2;
        this
    }
end

define C = class extends B
    field x  % Shadow again!
    method init = proc() {
        .<super>init();
        set x = 3;
        this
    }
    method getMyX = proc() x
    method getParentX = proc() <super>x
end

define obj = .<new C>init()
.<obj>getMyX()      % 3
.<obj>getParentX()  % 2
% Can we get A's x? Not directly from C...
```

**Critical Thinking Questions:**

24. What happens when multiple classes in a hierarchy have the same field name?
    <br>**When multiple classes in a hierarchy have the same field name, each class gets its own seperate instance of that field. This is called Field Shadowing.

25. Can you access A's `x` from C's method? (This is a limitation we'll address tomorrow!)
    <br>** We cannot access A's 'x' from C's method because C is an instance of B, not A. We could access A's `x` through B.

26. Draw the object structure showing all three `x` fields. How are they organized?

**Synthesis Question:**

27. Compare this to Java: In Java, fields are not virtual/polymorphic but methods are. What have you discovered about fields in OBJ?

---

## Integration Challenge (10 minutes)

### Design Your Own Class Hierarchy

Working as a group, design a small class hierarchy for a simple game:

```obj
% Your task: Complete this hierarchy
define GameObject = class
    static totalObjects = 0
    field x
    field y
    field id

    method init = proc(xPos, yPos) {
        % TODO: Initialize fields, increment totalObjects, assign unique id
        % set x = ?
        % set y = ?
        % set <GameObject>totalObjects = ?
        % set id = ?
        % this
    }

    method move = proc(dx, dy) {
        % TODO: Update position
        % set x = ?
        % set y = ?
        % this
    }

end

define Player = class extends GameObject
    field health
    field score

    % TODO: Add init method that calls super and sets health=100, score=0
    % method init = proc(xPos, yPos) {
    %     .<super>init(xPos, yPos);
    %     set health = 100;
    %     set score = 0;
    %     this
    % }

    % TODO: Add takeDamage method that reduces health

    % TODO: Add addPoints method that increases score
end

define Enemy = class extends GameObject
    field damage

    % TODO: Add appropriate methods
end

% Test your hierarchy:
% - Create 2 players and 3 enemies
% - Move them around
% - Have players take damage
% - Check that totalObjects is correct
```

**Group Discussion:**

28. What design decisions did you make about initialization?

29. How did you handle calling parent methods?

30. What would you add to make this more realistic?

---

## Reflection (5 minutes)

**Individual Reflection** (write your own answers):

31. What surprised you most about how OBJ handles object-oriented programming?

32. What's one thing OBJ does that you wish your favorite language did?

33. What's still confusing that you want to explore tomorrow?

**Group Share:**

34. Share one "aha!" moment your group had during this activity.

---

## Day 1 Summary

Today you discovered:

- Classes are first-class values (can be assigned to variables)
- Objects have independent field instances
- Methods can return `this` for chaining
- Static members belong to classes, not instances
- Inheritance creates object parts with potentially shadowed fields
- The `<expr>member` syntax for navigating different environments

Tomorrow we'll explore:

- Polymorphism and dynamic dispatch
- Advanced scope symbols (`self`, `myclass`, `superclass`, `<!@>`)
- How to navigate complex inheritance hierarchies
- The difference between shallow and deep binding

---

_Course content developed by Declan Gray-Mullen for WNEU with Claude_
