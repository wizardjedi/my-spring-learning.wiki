Мы уже использовали Jetty в разделе про spring MVC как плагин для Maven. В этом разделе будет рассказано о непосредственно сервере Jetty.

# Минимальный репозиторий с зависимостями для Jetty

Создадим минимальный проект maven и добавим зависимости, которые будут использоваться в дальнейшем.

Добавляем не только базовые зависимости, а зависимости, который будут использованы позднее. Например, чтобы использовать знакомый стек технологий для Web-application добавим зависимость jetty-webapp. Однако, для действительно минимально приложения это и не требуется.

Добавим следующие зависимости:
 * jetty
 * Spring framework
 * jetty-jsp
 * jstl
 * slf4j
 * logback
 * apache tiles

И сконфигурируем плагины для сборки.

pom.xml
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
		 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>

	<groupId>com.a1systems</groupId>
	<artifactId>base_jetty</artifactId>
	<version>1.0-SNAPSHOT</version>
	<packaging>jar</packaging>

	<name>base_jetty</name>
	<url>http://maven.apache.org</url>

	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<slf4j.version>1.7.5</slf4j.version>
		<logback.version>1.0.13</logback.version>
		<spring.version>3.2.3.RELEASE</spring.version>
		<junit.version>4.11</junit.version>
		<apache.tiles.version>3.0.1</apache.tiles.version>
		<jetty.version>9.0.3.v20130506</jetty.version>
		<jstl.version>1.2</jstl.version>

		<mcp.source.version>1.7</mcp.source.version>
		<mcp.target.version>1.7</mcp.target.version>
		<mcp.version>3.1</mcp.version>

		<maven.dependency.plugin.version>2.5.1</maven.dependency.plugin.version>
		<maven.jar.plugin.version>2.4</maven.jar.plugin.version>
	</properties>

	<dependencies>
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>${junit.version}</version>
			<scope>test</scope>
		</dependency>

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

		<!-- Jetty -->
		<dependency>
			<groupId>org.eclipse.jetty</groupId>
			<artifactId>jetty-spring</artifactId>
			<version>${jetty.version}</version>
		</dependency>

		<dependency>
			<groupId>org.eclipse.jetty</groupId>
			<artifactId>jetty-server</artifactId>
			<version>${jetty.version}</version>
		</dependency>

		<dependency>
			<groupId>org.eclipse.jetty</groupId>
			<artifactId>jetty-servlet</artifactId>
			<version>${jetty.version}</version>
		</dependency>

		<dependency>
			<groupId>org.eclipse.jetty</groupId>
			<artifactId>jetty-servlets</artifactId>
			<version>${jetty.version}</version>
		</dependency>

		<dependency>
			<groupId>org.eclipse.jetty</groupId>
			<artifactId>jetty-webapp</artifactId>
			<version>${jetty.version}</version>
		</dependency>

		<dependency>
			<groupId>org.eclipse.jetty</groupId>
			<artifactId>jetty-deploy</artifactId>
			<version>${jetty.version}</version>
		</dependency>

		<!-- JSP and JSTL SUPPORT -->
		<dependency>
			<groupId>org.eclipse.jetty</groupId>
			<artifactId>jetty-jsp</artifactId>
			<version>${jetty.version}</version>
		</dependency>
		<dependency>
			<groupId>javax.servlet</groupId>
			<artifactId>jstl</artifactId>
			<version>${jstl.version}</version>
			<scope>provided</scope>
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

		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-web</artifactId>
			<version>${spring.version}</version>
		</dependency>

		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-webmvc</artifactId>
			<version>${spring.version}</version>
		</dependency>

		<!-- Apache tiles -->
		<dependency>
			<groupId>org.apache.tiles</groupId>
			<artifactId>tiles-core</artifactId>
			<version>${apache.tiles.version}</version>
		</dependency>

		<dependency>
			<groupId>org.apache.tiles</groupId>
			<artifactId>tiles-jsp</artifactId>
			<version>${apache.tiles.version}</version>
		</dependency>
	</dependencies>

	<build>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>${mcp.version}</version>
				<configuration>
					<source>${mcp.source.version}</source>
					<target>${mcp.target.version}</target>
				</configuration>
			</plugin>

			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-jar-plugin</artifactId>
				<configuration>
					<archive>
						<addMavenDescriptor>false</addMavenDescriptor>
						<compress>true</compress>
						<manifest>
							<addClasspath>true</addClasspath>
							<classpathPrefix>libs/</classpathPrefix>
							<mainClass>com.a1systems.base_jetty.App</mainClass>
						</manifest>
					</archive>
				</configuration>
				<version>${maven.jar.plugin.version}</version>
			</plugin>

			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-dependency-plugin</artifactId>
				<executions>
					<execution>
						<id>copy-dependencies</id>
						<phase>package</phase>
						<goals>
							<goal>copy-dependencies</goal>
						</goals>
						<configuration>
							<outputDirectory>${project.build.directory}/libs</outputDirectory>
						</configuration>
					</execution>
				</executions>
				<version>${maven.dependency.plugin.version}</version>
			</plugin>
		</plugins>
	</build>
</project>
```

В проекте уже есть `logback.xml` с настройкой логирования.

Репозиторий находится по адресу https://github.com/wizardjedi/my-spring-learning/tree/pres_0_10_0 ветка pres_0_10_0.

# Запуск минимального jetty программно на порту 9090

Теперь запустим jetty программно (без использования Spring). Для запуска jetty необходимо создать объект `Server` и передать ему в качестве параметра коннектор, отвечающий за принятие подключений. В нашем случае это будет `NetworkTrafficSelectChannelConnector`.

```java
package com.a1systems.base_jetty;

import org.eclipse.jetty.server.Connector;
import org.eclipse.jetty.server.Server;
import org.eclipse.jetty.server.nio.NetworkTrafficSelectChannelConnector;

public class App
{
    public static void main( String[] args ) throws Exception
    {
        Server server = new Server();

		NetworkTrafficSelectChannelConnector connector = new NetworkTrafficSelectChannelConnector(server);
		connector.setPort(9090);
		connector.setReuseAddress(true);

		server.setConnectors(new Connector[]{connector});

		server.start();
		server.join();
    }
}
```

`server.start()` - запускает сервер, а `server.join()` ожидает завершения потока web-сервера.

Соберём проект и посмотрим на вывод в браузере.

```
$ mvn clean compile exec:java -Dexec.mainClass=com.a1systems.base_jetty.App
...
2013-06-22 10:51:57.505 INFO  org.eclipse.jetty.server.Server - jetty-9.0.3.v20130506
2013-06-22 10:51:57.537 INFO  o.e.j.s.n.NetworkTrafficSelectChannelConnector - Started NetworkTrafficSelectChannelConnector@73520584{HTTP/1.1}{0.0.0.0:9090}
```

И перейдём в браузере по адресу http://127.0.0.1:9090/

![jetty screenshot](images/jetty/base_jetty_0.png)

То есть web-сервер запущен и работает на порту 9090, но нет контента для отображения.

Репозиторий находится по адресу: https://github.com/wizardjedi/my-spring-learning/tree/pres_0_10_1 ветка pres_0_10_1

# Запуск Spring MVC webapp из Jetty

Фактически в предыдущем примере мы запустили минимальный jetty. Теперь необходимо добавить поддержку сервлетов. Чтобы использовать уже знакомые технологии воспользуемся запуском Spring MVC DispatcherServlet в jetty с использованием WebAppContext (фактически jetty будет искать `web.xml` для настройки сервлетов).

Нами будет настроены обработчики для запуска web-приложения в jetty.

За запуск webapp в jetty отвечает `WebAppContext`. Настроим данный класс:

```java
WebAppContext webAppContext = new WebAppContext();
webAppContext.setContextPath("/");
webAppContext.setResourceBase(Thread.currentThread().getContextClassLoader().getResource("webapp").toExternalForm());
```

В связи с тем, что в качестве базы для загрузки ресурсов jetty принимает URL, необходимо сделать ряд настроек, чтобы jetty мог получать ресурсы из classpath. Дело осложняется тем, что наш пример может быть запущен и из-под maven, так и как отдельный jar, кроме того мы можем не знать имя jar-файла. В зависимости от типа запуска вызов `Thread.currentThread().getContextClassLoader().getResource("webapp").toExternalForm()` будет возвращать разные значения:
 * `target/classes/webapp` - в случае, если запуск через `mvn exec:java ...`
 * `jar:jetty-1.0-SNAPSHOT.jar!/webapp` - в случае, если запуск собранного jar-файла

Сам jetty не может определить ресурс, если указать его через `classpath:`.

После настройка `WebAppContext` необходимо обернуть его в ряд обработчиков и установить обработчик в jetty.

```java
Server server = new Server();

NetworkTrafficSelectChannelConnector connector = new NetworkTrafficSelectChannelConnector(server);
connector.setPort(9090);
connector.setReuseAddress(true);

server.setConnectors(new Connector[]{connector});

// setup web app
WebAppContext webAppContext = new WebAppContext();
webAppContext.setContextPath("/");
webAppContext.setResourceBase(Thread.currentThread().getContextClassLoader().getResource("webapp").toExternalForm());

ContextHandlerCollection contextHandlerCollection = new ContextHandlerCollection();
contextHandlerCollection.addHandler(webAppContext);

HandlerCollection handler = new HandlerCollection();

handler.addHandler(contextHandlerCollection);

server.setHandler(handler);

// Run jetty
server.start();
server.join();
```

Запустим приложение.



# Запуск встроенного Jetty (embedded jetty)

!TODO!