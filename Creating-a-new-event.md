You can create a new event by implementing the `Event` interface.

1. Create a new class.
2. Implement the `Event` interface.
3. Done.

```java
public class MyEvent implements Event {
    private final String message;

    public MyEvent(String message) {
        this.message = message;
    }

    public String getMessage() {
        return message;
    }
}
```