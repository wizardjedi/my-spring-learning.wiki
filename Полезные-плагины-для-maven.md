### Сборка JAR

Для сборки Jar-файла необходимо использовать соответствующий плагин.

pom.xml
```xml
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
				<mainClass>a1s.client.App</mainClass>
			</manifest>
		</archive>
	</configuration>
	<version>2.4</version>
</plugin>
```

В данном случае загружается плагин для сборки в jar-файл и производятся настройки:
 * `<addMavenDescriptor>false</addMavenDescriptor>` - отключает копирование `pom.xml` и `pom.properties` в `META-INF/maven`
 * `<compress>true</compress>` - использовать сжатие
 * `<addClasspath>true</addClasspath>` - добавить зависимости в classpath манифеста
 * `<classpathPrefix>libs/</classpathPrefix>` - путь к библиотекам зависимостей, которые добавляются в classpath
 * `<mainClass>a1s.client.App</mainClass>` - полное имя класса, в котором используется метод `main`

### Копирование зависимостей

```xml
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
	<version>2.5.1</version>
</plugin>
```

Данный плагин копирует файлы зависимостей в соответствующую директорию при сборке.
Данный плагин реализует цель `copy-dependencies`, которая включается на этапе `package`.
В качестве конфигурации передаётся директория для копирования файлов зависимостей (`${project.build.directory}/libs`), в нашем случае это будет `target/libs`.

### Embedded Jetty

```xml
<plugin>
	<groupId>org.mortbay.jetty</groupId>
	<artifactId>jetty-maven-plugin</artifactId>
	<version>8.1.8.v20121106</version>
	<configuration>
		<scanIntervalSeconds>10</scanIntervalSeconds>
		<stopKey>foo</stopKey>
		<stopPort>9999</stopPort>
		<connectors>
			<connector implementation="org.eclipse.jetty.server.nio.SelectChannelConnector">
				<port>9090</port>
				<maxIdleTime>60000</maxIdleTime>
			</connector>
		</connectors>
	</configuration>
</plugin>
```

Рассмотрим настраиваемые свойства:
* `scanIntervalSeconds` - интервал в секундах через который Jetty проверяет директории на изменения для редеплоя приложения
* `connectors` - список подключений
* `port` - настраивает порт, на котором будет запущен jetty

После подключения плагина стало возможным проводить развёртывание проекта с использованием команды `mvn jetty:run`.

### Работа с системами контроля версий
### Проставление версии build'а для проекта
pom.xml
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
		 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>a1s</groupId>
	<artifactId>client</artifactId>
	<version>1.0</version>
	<packaging>jar</packaging>
	<name>client</name>

	<parent>
		<groupId>a1s</groupId>
		<artifactId>module_project</artifactId>
		<version>1.0</version>
		<relativePath>../pom.xml</relativePath>
	</parent>

	<scm>
		<connection>scm:svn:http://127.0.0.1/svn/my-project</connection>
		<developerConnection>scm:svn:https://127.0.0.1/svn/my-project</developerConnection>
		<tag>HEAD</tag>
		<url>http://127.0.0.1/websvn/my-project</url>
	</scm>

	<dependencies>
		<dependency>
			<groupId>a1s</groupId>
			<artifactId>server</artifactId>
			<version>1.0</version>
		</dependency>
	</dependencies>

	<build>
		<finalName>${project.name}-${buildNumber}</finalName>
		<plugins>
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
							<mainClass>a1s.client.App</mainClass>
						</manifest>
						<manifestEntries>
							<Implementation-Build>${buildNumber}</Implementation-Build>
						</manifestEntries>
					</archive>
				</configuration>
				<version>2.4</version>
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
				<version>2.5.1</version>
			</plugin>

			<plugin>
				<groupId>org.codehaus.mojo</groupId>
				<artifactId>buildnumber-maven-plugin</artifactId>
				<version>1.1</version>
				<executions>
					<execution>
						<phase>validate</phase>
						<goals>
							<goal>create</goal>
						</goals>
					</execution>
				</executions>
				<configuration>
					<revisionOnScmFailure>1</revisionOnScmFailure>
					<doCheck>true</doCheck>
					<buildNumberPropertyName>buildNumber</buildNumberPropertyName>
					<doUpdate>true</doUpdate>
					<format>${version}.{0,number}</format>
					<items>
						<item>buildNumber</item>
					</items>
				</configuration>
			</plugin>
		</plugins>
	</build>
</project>
```

### Добавление версии в manifest jar файла
### Добавление версии и номера build'а в имя jar-файла
### Генерация номера build'а с привязкой ко времени
### Генерация сложного номера build'а
### Форматирование номера build'а