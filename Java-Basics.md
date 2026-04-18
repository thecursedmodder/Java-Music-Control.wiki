# **Tutorial**
I recommend watching some Java tutorials; while they aren't strictly necessary for JMT, they'll help you understand everything better and create better triggers.
https://www.youtube.com/watch?v=G1ifRRtJm7w&list=PLKGarocXCE1Egp6soRNlflWJWc44sau40

Also, don't be afraid to ask an AI what something is! AI only becomes a problem when you don't understand what the code it spits out is doing.

# **Java Objects**

Java is an object-based coding language. Essentially, objects are multiple instances of the same code that are independent of each other. For example, when you spawn a zombie in Minecraft, it puts it into a list, which is a collection of Objects that is exclusive to its class type. So, every time you summon a new zombie, it creates an instance of the Zombie class. Each instance can have different variable values. For example, health in one Zombie could be 15 while the other is at 20. However, other mobs extend the Zombie class; this allows their code to be modified. The Husk, Drowned, and Zombie Villager all extend the Zombie class. What's nice about that is they can still be entered in a Zombie list. Essentially, for JMT, you extend the TriggerBase class and add your custom trigger to a list.

# **Java Syntax**

Syntax is essentially the rules of the language and how things must be done. Check out [this page](https://www.w3schools.com/java/java_syntax.asp) for basic syntax. 
There are some keywords you are going to see often, these consist of public, protected, private, static, and volatile  

**public**: the field can be accessed from outside of the class.

**protected**: the field can be accessed by other classes by extending the class it's located in.

**private**: the field can only be accessed by the class.

**static**: the field can be accessed from anywhere at any time.

When variables are not **static**, they become part of the object, but **static** variables will be shared across all instances of an object. As for **volatile**, it doesn't affect your ability to create triggers, so we will not cover them; for details, look [here](https://www.geeksforgeeks.org/java/volatile-keyword-in-java/). 

# **Code Breakdown**

<img width="724" height="424" alt="Example" src="https://github.com/user-attachments/assets/24f6717f-2e44-43ed-9943-e5c498fac696" />

**1:** The package at the top of the screen indicates where this class is located in a file tree; it's not something you will need to do manually with IntelliJ.

**2:** The import statements are also done automatically in IntelliJ; they tell Java where the class that you're using is.

**3:** Now we see it's the start of a class, and that it can be accessed anywhere because it is **public**. It also extends TriggerBase, which you can middle-click on with IntelliJ

**4:** This is a **constructor**; every time it is called, it creates a new instance of the class.

**5:** In the **constructor**, we see the **super()** with all the values inside it. Since we have extended a class, we are just giving the extended class the variables for its **constructor**

**6:** This is accessing **DebugUI**, then calling the **watch** method. The watch method is a **void**, so it doesn't return any values; it adds values to a watch list under the category of **this.getClass()** and assigns it a name ("state"). The value it's monitoring is the status of the trigger using a **Lambda** expression, which returns the value of the method. More details about Lambda's [here](https://www.w3schools.com/java/java_lambda.asp).

**7:** We are setting a **boolean** to true. It doesn't look like it's defined in the class because it is in the superclass. See the very last image below for the superclass.

8: We are **overriding** the method **canPlay** so we can replace it with our own conditions.

9: This is what we call a method; it's not **static**, so it's a per-instance **boolean**, and it can be accessed from outside our class because it's **public**.

10: When the method is called, we return if the **isDeadOrDying** and the original code for the **canPlay** method before we overrode it. If one of the values is false, it returns as false. [This page](https://www.w3schools.com/java/java_operators_logical.asp) will be a great help for logic.

This is the super constructor.
<img width="1201" height="534" alt="image" src="https://github.com/user-attachments/assets/749beead-4e62-4f3d-974e-8b1a1ce88d65" />
