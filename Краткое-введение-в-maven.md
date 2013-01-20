Maven - средство сборки приложений с системой управления зависимостями.

# Запуск приложения

```
$ mvn exec:java -Dexec.mainClass="com.company.App"
```

# Очистка

```
$ mvn clean
```

# Сборка приложения

```
$ mvn clean install
```

# Проведение тестов

```
$ mvn test
```


## Проведение единичного теста

```
$ mvn -Dtest=testClass test
```


## Проведение единичного теста одного метода

```
$ mvn -Dtest=testClass#testSomeMethod test
```

## Проведение единичного теста по нескольким методам

```
$ mvn -Dtest=testClass#test*Method test
```

# Создание документации по проекту

```
$ mvn site
```