The world is the main class, it contains all managers to use it just write:

```java
import de.moldiy.moldiyecs.World;
...

World w = new World();
```
https://github.com/AnderWoche/MoldiyECS/blob/master/src/main/java/de/moldiy/moldiyecs/World.java

In the world you can now insert as many systems as you want. for this you need a system and a group, every system must be in a group.
```java
World w = new World();

w.getSystemManager().addSystem(new MySystem(), w.getSystemManager().getMainSystemGroup());
```


