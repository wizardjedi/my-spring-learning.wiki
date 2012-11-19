### Создание "анонимного" объекта

```java
new org.namespace.Class1();
```

```xml
<bean class="org.namespace.Class1">
```

### Создание объекта "с именем"

```java
Class1 class1 = new Class1();
```

```xml
<bean id="class1" class="org.namespace.Class1" />
```

""" Задание свойств объекта

```java
Class1 class1=new Class1();
class1.id=1;
class1.stringValue="String value";
```

```xml
<bean id="class1" class="org.namespace.Class1">
	<property name="id" value="1" />
	<property name="stringValue" value="String value" />
</bean>
```

сокращённый вариант с использованием `p-namespace`
```xml
<bean id="class1" class="org.namespace.Class1" p:id="1" p:stringValue="String value" />
```
