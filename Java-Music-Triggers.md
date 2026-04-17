# **Basic Trigger**

Creating your first trigger is as simple as creating a class file and extending [TriggerBase](https://github.com/thecursedmodder/Java-Music-Triggers/blob/main/src/main/java/net/cursedmodder/javatriggers/triggers/base/TriggerBase.java). Now, you must create your constructor; I recommend the one shown. As for songs, we will go into more detail later. Next, you **NEED TO** override the canPlay method. In the return statement, you must include super.canPlay(), it handles other logic, such as whether any songs can play. Now this is where it gets fun, you can put almost any combination of booleans in this return statement. For example, you could have the player be below 10 health, in the ocean, underwater, at night, and then the trigger would play only if all are applicable. Check out all of [ClientContext](https://github.com/thecursedmodder/Java-Music-Triggers/blob/main/src/main/java/net/cursedmodder/javatriggers/util/ClientContext.java).

<img width="699" height="221" alt="image" src="https://github.com/user-attachments/assets/2394b3fc-2c8d-41e2-903e-85d6623efb3c" />

# **Basic Song**

Basic songs can be attached to any triggers in their constructors. You can also set values like fade-in, fade-out, volume, and start time.

<img width="660" height="67" alt="image" src="https://github.com/user-attachments/assets/06cd3098-5fdd-4c41-a91b-17217c45e445" />

You will see multiple methods for accessing the stats; they all return the Song object, so it makes registering songs fairly easy.
<img width="886" height="73" alt="image" src="https://github.com/user-attachments/assets/ab7b7444-49f3-4156-969f-2b8b6fd184af" />

## **Layered Song**


