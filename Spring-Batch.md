[Spring Batch](http://projects.spring.io/spring-batch/) ([http://projects.spring.io/spring-batch/](http://projects.spring.io/spring-batch/) далее SB) - это библиотека, входящая в состав подпроектов Spring Framework, которая реализует инфраструктуру для выполнения пакетных фоновых заданий.

SB позволяет:
 * декларативно описывать задания
 * имеет в своём составе множество реализаций задач, адаптеров, "читателей", "писателей" и "процессоров" для различных технологий (JMS, AMQP, RDBMS, NoSQL и т.д. )
 * разделять задачи на повторно используемые шаги
 * имеет механизмы для запуска, останови и перезапуска задач
 * позволяет настраивать пакетную обработку
 * позволяет распараллеливать задачи
 * позволяет повторять задачи или шаги (retry)
 * реализует слежение за этапами выполнения задачи
 * фиксирует результат выполнения задач 
 * позволяет настраивать ход выполнения задачи (например, если не выполнился некоторый шаг, то перейти на другой шаг)
 * имеет в своём составе WEB-интерфейс для управления задачами

SB не умеет:
 * Планировать задачи
 * TODO!

# Общие сведения о системе

## Задачи
Задачи в SB называются Job. Каждая задача состоит из этапов(шагов) выполнения. Задача может быть выполнена успешно только в том случае, если каждый шаг завершился успешно. Шаги могут выполняться несколько раз.

Каждый шаг(Step) осуществляет обработку данных. Обработка данных состоит из 3 этапов:
 * Чтение (реализует чтение Reader)
 * Обработки (реализует обработку Processor)
 * Запись (реализует запись Writer)

Если шаг реализует какой-то другой механизм, то можно реализовать собственную реализацию (Tasklet).

На каждом этапе возможно слежение за этапами обработки с помощью слушателей событий (Listener).

Задача получает параметры выполнения через задания параметров задачи (JobParameters).

## Инфраструктура

В составе SB есть ряд важных компонент, которые необходимо описать:
 * JobRepository - основной компонент, который хранит всю мета-информацию по задаче: историю запусков и статусов, контексты, параметры, историю и статусы запуска шагов и т.д. JobRepository поставляется в 2-х реализациях: JobRepository для базы данных и JobRepository построенный поверх хранилища в памяти (ConcourrentHashMap).
 * JobLauncher - компонент, который непосредственно осуществляет запуск задач на выполнение.

Кроме того, в состав SB уже входят скрипты создания соответствующих таблиц в БД для основных поставщиков баз данных.

![model](http://docs.spring.io/spring-batch/trunk/reference/html/images/spring-batch-reference-model.png)

# Простой проект

Создадим базовый проект Maven. Добавим основные зависимости. Всё стандартно.

```xml
<properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>

        <slf4j.version>1.7.12</slf4j.version>
        <logback.version>1.1.3</logback.version>
        <spring.version>4.2.1.RELEASE</spring.version>
    </properties>

    <dependencies>
        <!-- logback -->
        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-core</artifactId>
            <version>${logback.version}</version>
        </dependency>
        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-classic</artifactId>
            <version>${logback.version}</version>
        </dependency>
        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-access</artifactId>
            <version>${logback.version}</version>
        </dependency>

        <!-- SLF4J -->
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>jcl-over-slf4j</artifactId>
            <version>${slf4j.version}</version>
        </dependency>
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>jul-to-slf4j</artifactId>
            <version>${slf4j.version}</version>
        </dependency>
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
            <version>${slf4j.version}</version>
            <type>jar</type>
        </dependency>
        
        <!-- Spring framework dependency -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-core</artifactId>
            <version>${spring.version}</version>
            <exclusions>
                <exclusion>
                    <artifactId>commons-logging</artifactId>
                    <groupId>commons-logging</groupId>
                </exclusion>
            </exclusions>
        </dependency>

        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-beans</artifactId>
            <version>${spring.version}</version>
        </dependency>

        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>${spring.version}</version>
        </dependency>
    </dependencies>
```

Добавим файл `logback.xml`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
	<contextListener class="ch.qos.logback.classic.jul.LevelChangePropagator">
		<resetJUL>true</resetJUL>
	</contextListener>

	<jmxConfigurator />

	<appender name="console" class="ch.qos.logback.core.ConsoleAppender">
		<encoder>
			<pattern>%date{yyyy-MM-dd HH:mm:ss} %.-1level %logger %msg%n</pattern>
		</encoder>
	</appender>

	<logger name="org.springframework" level="info" />

	<root level="debug">
		<appender-ref ref="console" />
	</root>
</configuration>
```

Создадим базовый класс приложения.

```java
package learn;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;


public class App {
    public static final Logger logger = LoggerFactory.getLogger(App.class);
    
    public static void main(String[] args) {
        logger.info("Application started");
    }
}
```

Теперь добавим зависимость непосредственно от spring batch.

```xml
    <properties>
        <spring.batch.version>3.0.5.RELEASE</spring.batch.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.batch</groupId>
            <artifactId>spring-batch-core</artifactId>
            <version>${spring.batch.version}</version>
        </dependency>
    </dependencies>
```

Можно приступать к описанию конфигурации и задания. Создадим простейшее задание, которое только выводит сообщение на экран с переданным параметром.

TODO:
 * ExecutionListener
 * JobExecutionListener
 * StepExecutionListener
 * abstract parent job
 * ExecutionContextPromotionListener 
 * TaskLet
 * Quartz as scheduler
 * SystemCommandTasklet
 * JobParameters
 * JobParameterBuilder

Links:
 * http://www.javacodegeeks.com/2015/03/spring-batch-tutorial.html