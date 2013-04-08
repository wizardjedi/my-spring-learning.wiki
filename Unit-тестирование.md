### Краткое введение в Unit тестирование

Unit-тестирование важная составляющая процесса разработки приложения. Unit-тестирование позволяет быть уверенным в изменениях, что они не "ломают" ранее реализованную логику. 

unit-тестирование сводится к проверке условий (утверждений), которые в Junit представлены как вызов метода `assert*`.

### Добавление зависимостей JUnit в проект Maven

В качестве библиотеки для проведения unit-тестирования будем использовать JUnit версии 4.11.
Добавим в pom.xml следующую зависимость:

pom.xml
```xml
<dependency>
	<groupId>junit</groupId>
	<artifactId>junit</artifactId>
	<version>4.11</version>
	<scope>test</scope>
</dependency>
```

`<scope>test</scope>` - указывает, что это зависимость на время проведения тестов

Минимальный тест будет выглядеть как:
AppTest.java
```java
package learn.sprofile;

import junit.framework.TestCase;

public class AppTest extends TestCase {
	@Test
	public void testSomeData() {
		assertTrue("Constant is not true", true);
	}
}

```

Данный тест имеет 1 тестовый метод в котором проверяется 1 утверждение, в случае неверности устверждения будет выведена строка "Constant is not true". Тестовый метод помечен с помощью аннотации `@Test`.

### Запуск тестов на выполнение в Maven

Для запуска тестов в maven используется surefire-plugin.

Запуск тестов приложения
```
$ mvn test
```

Запуск единичного теста
```
$ mvn test -Dtest=TestClass
```

Запуск метода в тесте
```
$ mvn test -Dtest=TestClass#someMethod
```

Запуск всех методов, наичнающихся в `testRequest` в классе теста
```
$ mvn test -Dtest=TestClass#testRequest*
```

todo!

### Запуск тестов на выполнение в IDE на примере NetBeans

В IDE(eclipse, netbeans, idea) существует возможность запуска тестов непосредственно из IDE и в IDE же и смотреть результаты тестов.

Рассмотрим запуск и анализ результатов тестов в NetBeans.

todo!

### Интеграция JUnit и Spring

todo!

### Утверждения hamcrest для коллекций

todo!

### Тестирование БД

todo!

### Создание моков с помощью Mockito

todo!
