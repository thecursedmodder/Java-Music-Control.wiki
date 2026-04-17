# **Basic Trigger**

Creating your first trigger is as simple as creating a class file and extending [TriggerBase](https://github.com/thecursedmodder/Java-Music-Triggers/blob/main/src/main/java/net/cursedmodder/javatriggers/triggers/base/TriggerBase.java). Now, you must create your constructor; I recommend the one shown. As for songs, we will go into more detail later. Next, you **NEED TO** override the canPlay method. In the return statement, you must include super.canPlay(), it handles other logic, such as whether any songs can play. Now this is where it gets fun, you can put almost any combination of booleans in this return statement. For example, you could have the player be below 10 health, in the ocean, underwater, at night, and then the trigger would play only if all are applicable. Check out all of [ClientContext](https://github.com/thecursedmodder/Java-Music-Triggers/blob/main/src/main/java/net/cursedmodder/javatriggers/util/ClientContext.java).

<img width="699" height="221" alt="image" src="https://github.com/user-attachments/assets/2394b3fc-2c8d-41e2-903e-85d6623efb3c" />

# **Basic Song**
