### Creating a new listener

To create a new listener, you create a new class and implement the `Listener` interface.

1. Create a new class.
2. Implement the `Listener` interface.
3. Create a method that accepts an event as a parameter.
4. Add the `@EventListener` annotation to the method.
5. Done.

```java
public class MyListener implements Listener {
    @EventListener
    public void onMyEvent(MyEvent event) {
        System.out.println(event.getMessage());
    }
}
```