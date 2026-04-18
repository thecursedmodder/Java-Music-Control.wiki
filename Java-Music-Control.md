# **SetUp**

First, you need to change the [origin variable](https://github.com/thecursedmodder/Java-Music-Triggers/blob/53455bf96c73e41f0ed2511d07bcbc5c04a08c2c/src/main/java/net/cursedmodder/javatriggers/JavaTriggers.java#L30) to your mod constructor class, `JavaTriggers.origin = YourClass.class;`

## **Debug Gui**
JMC has a built-in debug window that allows you to watch triggers and any variables in real time. First, you need to change [this boolean](https://github.com/thecursedmodder/Java-Music-Triggers/blob/cf862c5d69e18f2348cfc8e933adc608a5ba0abb/src/main/java/net/cursedmodder/javatriggers/JavaTriggers.java#L26) to true. That should be done first thing in your mod constructor's `JavaTriggers.TriggerDebugScreen = true`. 


# **Basic Trigger**

Creating your first trigger is as simple as creating a class file and extending [TriggerBase](https://github.com/thecursedmodder/Java-Music-Triggers/blob/main/src/main/java/net/cursedmodder/javatriggers/triggers/base/TriggerBase.java). Now, you must create your constructor; I recommend the one shown. As for songs, we will go into more detail later. Next, you **NEED TO** override the [canPlay](https://github.com/thecursedmodder/Java-Music-Triggers/blob/53455bf96c73e41f0ed2511d07bcbc5c04a08c2c/src/main/java/net/cursedmodder/javatriggers/triggers/base/TriggerBase.java#L110) method. In the return statement, you must include super.canPlay(), it handles other logic, such as whether any songs can play. Now this is where it gets fun, you can put almost any combination of booleans in this return statement. For example, you could have the player be below 10 health, in the ocean, underwater, at night, and then the trigger would play only if all are applicable. Check out all of [ClientContext](https://github.com/thecursedmodder/Java-Music-Triggers/blob/main/src/main/java/net/cursedmodder/javatriggers/util/ClientContext.java).

<img width="699" height="221" alt="image" src="https://github.com/user-attachments/assets/2394b3fc-2c8d-41e2-903e-85d6623efb3c" />

# **Basic Song**

Basic songs can be attached to any triggers in their constructors. You can also set values like fade-in, fade-out, volume, and start time.

<img width="660" height="67" alt="image" src="https://github.com/user-attachments/assets/06cd3098-5fdd-4c41-a91b-17217c45e445" />


You will see multiple methods for changing the stats; they all return the Song object, so it makes registering songs fairly easy.
<img width="886" height="73" alt="image" src="https://github.com/user-attachments/assets/ab7b7444-49f3-4156-969f-2b8b6fd184af" />

# **Layered Song**

So many possibilities! Your imagination is the limit. Creating layered songs is quite a bit harder, since you need to create music or source songs from other games that are intended for this type of playback. However, it immerses the player in the game so much more if done right.

Each layer has its own playing condition and ID. And every layer is called a LayerCondition; it's made of the song name (should be the same name as your main song), file type, and playCondition, which is a lambda expression. For each layer, you can set a fade-in, fade-out, and volume (0-1.2).
<img width="1270" height="130" alt="image" src="https://github.com/user-attachments/assets/00aa1e2a-8e1a-4fd4-afa5-cdc4baad5329" />

In the resources folder, layered songs will look like this. We have the main melody "lurkers.mp3" and each layer "lurkers_layer1-4". The layers of a song are automatically assigned _layer after the name (song name + _layer + ID + fileType), along with their ID. These can replace BasicSong in all triggers without any problems.

<img width="182" height="106" alt="image" src="https://github.com/user-attachments/assets/c371b756-afb3-467b-b61b-c98c9384603f" />

I'll have a dedicated section on how to mix layered songs.


# **Advanced Theory**
**This is a section for the advanced modders!**

There are so many possibilities, so I want to cover some ideas and what variables you can change throughout the game. First off, you may have noticed that most of the variables are public, and almost none are final. You can change things like fade-in/out time or canSongPlay. You can tie these into values relating to the progression of the player, and other mods that are events that occur, or even things like time on a computer. You can essentially have all the control over the game's music system now. 
 





