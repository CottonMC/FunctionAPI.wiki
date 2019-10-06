As an experimental feature, functionapi also has a service loader based hook, so it can also run java code.

Service events must implement the event handler interface, and either override the `matchesEvent` method, or use the `@EventTarget` annotation to specify a target event. The annotation can be repeated. (the default implementation of this method is to check for the annotations)

You also have to put a file named `hu.frontrider.functionapi.events.runners.service.EventHandler` under the `META-INF/services` folder, then put the full classpath of the event handler in it. For more information, look up the java service loader.

Example:
```java
@EventTarget("minecraft:block/dirt/placed")
public class DirtPlaceService implements EventHandler {
    @Override
    public void fire(ServerCommandSource serverCommandSource) {
        System.out.println("dirt was placed down");
    }
}
```