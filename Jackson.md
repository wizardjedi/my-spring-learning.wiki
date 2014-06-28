# Сериализация с помощью правил (views)

```java
public class JsonViews {
    public static class Public { }
    public static class ExtendedPublic extends Public{ }
    public static class Internal extends ExtendedPublic { }
}
```

```java
ObjectWriter writerWithView = mapper.writerWithView(JsonViews.Public.class);

return writerWithView.writeValueAsString(object);
```