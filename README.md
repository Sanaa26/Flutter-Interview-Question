#1. Inheritance — extends
Think of inheritance as:
"This class IS a type of another class."

A child class gets properties and methods from one parent class.
class Animal {
  void eat() {
    print("Eating");
  }
}

class Dog extends Animal {
  void bark() {
    print("Barking");
  }
}

void main() {
  Dog dog = Dog();

  dog.eat();   // inherited
  dog.bark();  // own method
}

Here:
Animal
   ↑
  Dog

Dog is an Animal, so inheritance makes sense.
2. Mixin — with
A mixin is mainly for sharing behavior between unrelated classes.
mixin Logger {
  void log(String message) {
    print("LOG: $message");
  }
}

class UserService with Logger {
  void getUser() {
    log("Getting user");
  }
}

class PaymentService with Logger {
  void makePayment() {
    log("Making payment");
  }
}

Both classes can use Logger:
       Logger
       /    \
 UserService PaymentService

UserService is not a Logger and PaymentService is not a Logger.

They simply use the Logger behavior.
Main difference
Inheritance	Mixin
Uses extends	Uses with
Represents IS-A relationship	Represents HAS/USES behavior
Usually for parent-child relationship	Mainly for code/behavior reuse
A class can extend only one class	A class can use multiple mixins
Can inherit constructors/fields/methods	Mainly adds reusable behavior
Example: Dog extends Animal	Example: UserService with Logger


Multiple mixins
This is a major advantage:
mixin Logger {
  void log() => print("Log");
}

mixin Validator {
  bool validate() => true;
}

class UserService with Logger, Validator {
  void createUser() {
    log();

    if (validate()) {
      print("User created");
    }
  }
}

So:
UserService
   |
   +-- Logger behavior
   |
   +-- Validator behavior

Flutter real-world example
Flutter itself uses mixins heavily.

For example:
class MyScreen extends StatefulWidget {
  const MyScreen({super.key});

  @override
  State<MyScreen> createState() => _MyScreenState();
}

class _MyScreenState extends State<MyScreen>
    with WidgetsBindingObserver {

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    print(state);
  }
}

Here:
extends State<MyScreen>

means _MyScreenState inherits from State<MyScreen>.

And:
with WidgetsBindingObserver

adds the lifecycle-observer behavior.

So you can remember it like this:
extends = I am a specialized version of this class.
with = Give me this reusable behavior.
