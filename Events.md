### Creating a event

It's easy to create a event. Just create a class and implement the `Event` interface.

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

### Creating a event using records

You can also create a event using records. Just create a record and implement the `Event` interface.

1. Create a new record.
2. Implement the `Event` interface.
3. Done.

```java
public record MyRecordEvent(String message) implements Event {
}
```