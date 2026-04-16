# **The Main Java Feature We Will Use**

Java is what we call an object-based coding language. Basically, objects are multiple copies of the same code that are independent of each other. For example, when you spawn a zombie in Minecraft, it puts it into a list, which is a collection of Triggers. So, every time you summon a new zombie, it creates an instance of Zombie.class. Each instance can have different variable values, like health on one zombie could be 15 while the other is at 20. However, other mobs extend Zombie.class; this allows their code to be modified. The Husk, Drowned, and Zombie Villager all extend the zombie class. What's nice about that is they can still be entered into a zombie list. Essentially, for JMT, you extend the TriggerBase class and add your custom trigger to a list.


