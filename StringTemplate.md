String template ([http://www.stringtemplate.org/](http://www.stringtemplate.org/)) (далее ST) - это библиотека для обработки шаблонов. ST является подпроектом в составе Antlr ([http://www.antlr.org/](http://www.antlr.org/)). Собственно Antlr использует ST для генерации кода. ST был специально реализован для обработки шаблонов и генерации кода.

# Общие сведения
Создадим простой проект для иллюстрации работы ST.

Добавим зависимость ST в `pom.xml`.
```xml
<dependencies>
    <dependency>
        <groupId>org.antlr</groupId>
        <artifactId>ST4</artifactId>
        <version>4.0.8</version>
        <scope>compile</scope>
    </dependency>
</dependencies>
```

Добавим класс с методом `main`.

```java
package stringtemplate.learn;

import org.stringtemplate.v4.ST;

public class Main {
    public static void main(String[] args) {
        ST st = new ST("Hello, <place>!");
        
        st.add("place", "world");
        
        System.out.println(st.render());
    }
}
```

Выполним приложение.
```
$ mvn clean compile exec:java -D'exec.mainClass=stringtemplate.learn.Main'
...
Hello, world!
```

Как видим атрибут <place> был заменён на строку "world".

# Задание шаблонов с параметрами

ST отличается от других шаблонизаторов тем, что позволяет описывать шаблоны с параметрами.

Например, создадим шаблон для вывода кода объявление поля в Java. В качестве параметров будет передавать имя и тип поля.

Шаблон будет иметь следующий вид:

```
fieldDeclaration(type, name) ::= <<
	protected <type> <name>;
>>
```

Таким образом, был объявлен шаблон с именем `fieldDeclaration` с 2-мя параметрами:
 * `type`
 * `name`

Описание шаблона имеет следующий вид:
```
ИМЯ_ШАБЛОНА(ПАРАМЕТРЫ) ::= <<
	МНОГОСТРОЧНЫЙ_ШАБЛОН
>>
```

Так как мы создаём не "плоский" шаблон, а набор шаблонов, то нам необходимо внести ряд изменений для поддержки групп шаблонов.

Для начала объявим объект типа `STGroupTemplate`, который поддерживает описание групп шаблонов. Получение объекта шаблона осуществляется с помощью метода `getInstanceOf` куда передаётся название шаблона.

Результирующий код будет выглядеть так:
```java
package stringtemplate.learn;

import org.stringtemplate.v4.ST;
import org.stringtemplate.v4.STGroupString;

public class Main {
    public static void main(String[] args) {
        STGroupString st = 
            new STGroupString(
                "fieldDeclaration(type, name) ::= <<\n" +
                "        protected <type> <name>;\n" +
                ">>"
            );
        
        ST tpl = st.getInstanceOf("fieldDeclaration");
        
        tpl.add("type", "DefaultSmppSession");
        tpl.add("name", "smppSession");
        
        System.out.println(tpl.render());
    }
}
```

Запустим данный код и посмотрим на вывод.

```
$ mvn clean compile exec:java -D'exec.mainClass=stringtemplate.learn.Main'
...
protected DefaultSmppSession smppSession;
```

Как видно изменения были применены к нашим параметрам и на выходе была получена ожидаемая строка.

# Работа с подшаблонами

Как видно из предыдущего примера, шаблоны имеют имена и что более важно, могут быть использованы в тексте другого шаблона.

Например, мы можем реализовать вывод методов `get*` и `set*` для создаваемого поля.

Объявим соответствующие шаблоны:
```
setter(type, name) ::= <<
public void set<name>(<type> <name>) {
        this.<name> = <name>;
}
>>

getter(type, name) ::= <<
public <type> get<name>() {
        return this.<name>;
}
>>
```

Код же изменился только в части описания шаблона.

```java
package stringtemplate.learn;

import org.stringtemplate.v4.ST;
import org.stringtemplate.v4.STGroupString;

public class Main {
    public static void main(String[] args) {
        STGroupString st = 
            new STGroupString(
                "fieldDeclaration(type, name) ::= <<\n" +
                "        protected <type> <name>;\n" +
                "        <setter(type, name)>\n" +
                "        <getter(type, name)>\n" +
                ">>" +
                "setter(type, name) ::= <<\n" +
                "public void set<name>(<type> <name>) {\n" +
                "        this.<name> = <name>;\n" +
                "}\n" +
                ">>\n" +
                "\n" +
                "getter(type, name) ::= <<\n" +
                "public <type> get<name>() {\n" +
                "        return this.<name>;\n" +
                "}\n" +
                ">>"
            );
        
        ST tpl = st.getInstanceOf("fieldDeclaration");
        
        tpl.add("type", "DefaultSmppSession");
        tpl.add("name", "smppSession");
        
        System.out.println(tpl.render());
    }
}
```

Запустим приложение и посмотрим на вывод.
```
$ mvn clean compile exec:java -D'exec.mainClass=stringtemplate.learn.Main'
...
        protected DefaultSmppSession smppSession;
        public void setsmppSession(DefaultSmppSession smppSession) {
                this.smppSession = smppSession;
        }
        public DefaultSmppSession getsmppSession() {
                return this.smppSession;
        }
```

Как видим были созданы соответствующие методы.

# Добавление формата строк

ST осуществляет не простой вывод в поток, а применяет некоторые преобразования. Кроме того, при рендеринге значений возможна передача параметров в объект рендерера, который осуществляет вывод.

Например, подключим `StringRenderer`.

```java
import org.stringtemplate.v4.StringRenderer;
...
st.registerRenderer(String.class, new StringRenderer());
```

`StringRenderer` - это класс, который отвечает за рендеринг строк. Ему передаётся в частности параметр `format`, который изменяет строку.
Возможные форматы:
 * `upper` - привести к верхнему регистру
 * `lower` - привести к нижнему регистру
 * `cap` - сделать первую букву заглавной
 * `url-encode` - провести URL-кодирование

Передача параметров осуществляется посредством задания параметра и значения, после точки с запятой (;) после имени атрибута.

Пример.

```
<name;format="cap">
```

Данный механизм позволит нам реализовать преобразования для задания правильных имён для геттеров и сеттеров.

Изменим шаблоны следующим образом:
```
setter(type, name) ::= <<
public void set<name; format="cap">(<type> <name>) {
        this.<name> = <name>;
}
>>

getter(type, name) ::= <<
public <type> get<name; format="cap">() {
        return this.<name>;
}
>>
```

Как видим добавилось указание параметра формат для формирования имени геттеров и сеттеров.

Полный код класса.
```java
package stringtemplate.learn;

import org.stringtemplate.v4.ST;
import org.stringtemplate.v4.STGroupString;
import org.stringtemplate.v4.StringRenderer;

public class Main {
    public static void main(String[] args) {
        STGroupString st = 
            new STGroupString(
                "fieldDeclaration(type, name) ::= <<\n" +
                "        protected <type> <name>;\n" +
                "        <setter(type, name)>\n" +
                "        <getter(type, name)>\n" +
                ">>" +
                "setter(type, name) ::= <<\n" +
                "public void set<name; format=\"cap\">(<type> <name>) {\n" +
                "        this.<name> = <name>;\n" +
                "}\n" +
                ">>\n" +
                "\n" +
                "getter(type, name) ::= <<\n" +
                "public <type> get<name; format=\"cap\">() {\n" +
                "        return this.<name>;\n" +
                "}\n" +
                ">>"
            );
        
        st.registerRenderer(String.class, new StringRenderer());
        
        ST tpl = st.getInstanceOf("fieldDeclaration");
        
        tpl.add("type", "DefaultSmppSession");
        tpl.add("name", "smppSession");
        
        System.out.println(tpl.render());
    }
}
```

Запустим и посмотрим на вывод.
```
$ mvn clean compile exec:java -D'exec.mainClass=stringtemplate.learn.Main'
...
        protected DefaultSmppSession smppSession;
        public void setSmppSession(DefaultSmppSession smppSession) {
                this.smppSession = smppSession;
        }
        public DefaultSmppSession getSmppSession() {
                return this.smppSession;
        }
```

Теперь названия геттеров и сеттеров соответствуют правилам именования для java beans.

# Подгрузка шаблонов из фалов

ST поддерживает возможность получения шаблонов из файлов, а не в виде строки, как было показано ранее.

Создадим файл `tpl.stg` в директории `src/main/resources` следующего содержания
```
fieldDeclaration(type, name) ::= <<
        protected <type> <name>;
        <setter(type, name)>
        <getter(type, name)>
>>

setter(type, name) ::= <<
public void set<name; format="cap">(<type> <name>) {
        this.<name> = <name>;
}
>>

getter(type, name) ::= <<
public <type> get<name; format="cap">() {
        return this.<name>;
}
>>
```

Изменим код основного класса на загрузку из файла.

```java
package stringtemplate.learn;

import org.stringtemplate.v4.ST;
import org.stringtemplate.v4.STGroupFile;
import org.stringtemplate.v4.StringRenderer;

public class Main {
    public static void main(String[] args) {
        STGroupFile st = new STGroupFile("src/main/resources/tpl.stg");
        
        st.registerRenderer(String.class, new StringRenderer());
        
        ST tpl = st.getInstanceOf("fieldDeclaration");
        
        tpl.add("type", "DefaultSmppSession");
        tpl.add("name", "smppSession");
        
        System.out.println(tpl.render());
    }
}
```

Запустим проект для проверки.
```
$ mvn clean compile exec:java -D'exec.mainClass=stringtemplate.learn.Main'
...
        protected DefaultSmppSession smppSession;
        public void setSmppSession(DefaultSmppSession smppSession) {
                this.smppSession = smppSession;
        }
        public DefaultSmppSession getSmppSession() {
                return this.smppSession;
        }
```

Как видно вывод остался прежним, хотя шаблоны берутся не из строки, а из файла с шаблонами.

#
