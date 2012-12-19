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

Номер build'а может быть важным инструментов для отслеживания регрессионных багов или поиске неисправленостей при долгосрочной поддержке системы. Поэтому хотелось бы иметь увеличивающийся автоматический счётчик build'ов.

В maven подобной функциональности можно достичь с помощью `buildnumber-maven-plugin` из `org.codehaus.mojo`.

Данный плагин позволяет реализовывать версионность билдов на основе:
 * инкрементального счётчика
 * даты (timestamp)
 * версии из системы контроля версий

Данный плагин требует наличия секции с описанием параметров системы контроля версий, даже если используется инкрементальный счётчик или версия на основе времени, поэтому объявим fake'овый раздел `<scm />`.

pom.xml
```xml
<scm>
	<connection>scm:svn:http://127.0.0.1/svn/my-project</connection>
	<developerConnection>scm:svn:https://127.0.0.1/svn/my-project</developerConnection>
	<tag>HEAD</tag>
	<url>http://127.0.0.1/websvn/my-project</url>
</scm>
```

Теперь подкючим плагин для проставления номера build'а.

pom.xml
```xml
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
		<format>{0,number}</format>
		<items>
			<item>buildNumber</item>
		</items>
	</configuration>
</plugin>
```

Рассмотрим параметры более подробно:
 * `<revisionOnScmFailure>1</revisionOnScmFailure>` - номер присваиваемой ревизии в случае, если доступ в систему контроля версий закончился ошибкой
 * `<buildNumberPropertyName>buildNumber</buildNumberPropertyName>` - наименование свойства, в котором будет сохранён номер build'а
 * `<format>{0,number}</format>` - формат номера build'а в текущем случае просто цифровое значение
 * `<items />` - генерируемые значения
   * `<item>buildNumber</item>` - название счётчика

соберём проект:
```
$ mvn clean install
...
[INFO] --- buildnumber-maven-plugin:1.1:create (default) @ testbuildnumber ---
[INFO] Storing buildNumber: 1 at timestamp: 1355932828379
...
$ ls
buildNumber.properties  pom.xml  src  target
$ cat buildNumber.properties
#maven.buildNumber.plugin properties file
#Wed Dec 19 19:00:28 MSK 2012
buildNumber=1
```

в корне проекта был создан файл `buildNumber.properties`, в котором и будет сохраняться версия build'а.

### Добавление версии в manifest jar файла

Если рассмотреть манифест jar-файла из предыдущего примера, то в нём не окажется версии сборки.

```
$ unzip -p target/testbuildnumber-1.0.jar META-INF/MANIFEST.MF
Manifest-Version: 1.0
Built-By: wiz
Build-Jdk: 1.7.0
Created-By: Apache Maven 3.0.4
Main-Class: a1s.client.App
Archiver-Version: Plexus Archiver
```

Для добавления версии сборки в manifest необходимо добавить соответствующие настройки в плагин сборки jar-файла.

pom.xml (раздел `configuration/archive` плагина `maven-jar-plugin`)
```xml
<manifestEntries>
	<Implementation-Build>${buildNumber}</Implementation-Build>
</manifestEntries>
```

полный текст подключения jar-плагина будет таким:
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
			<manifestEntries>
				<Implementation-Build>${buildNumber}</Implementation-Build>
			</manifestEntries>
		</archive>
	</configuration>
	<version>2.4</version>
</plugin>
```

Соберём проект и просмотрим файл манифеста.

```
$ mvn clean install
...
$ unzip -p target/testbuildnumber-1.0.jar META-INF/MANIFEST.MF
Manifest-Version: 1.0
Built-By: wiz
Build-Jdk: 1.7.0
Created-By: Apache Maven 3.0.4
Implementation-Build: 2
Main-Class: a1s.client.App
Archiver-Version: Plexus Archiver
```
### Добавление версии и номера build'а в имя jar-файла

Иногда может понадобиться добавлять номер build'а к имени файла. Реализуем нумерацию в виде 1.0.12345, где 1.0 - версия, а 12345 - номер build'а.

Для этого внесём изменение в формат номера build'а:
```xml
<format>${project.version}.{0,number}</format>
```

добавим элемент `<finalName />` в раздел `<build />`.

```xml
<finalName>${project.name}-${buildNumber}</finalName>
```

Соберём проект и посмотрим, что получилось:

```
$ mvn clean intall
$ ls target/
classes  libs  surefire  surefire-reports  testbuildnumber-1.0.4.jar  test-classes
$ unzip -p target/testbuildnumber-1.0.4.jar META-INF/MANIFEST.MF
Manifest-Version: 1.0
Built-By: wiz
Build-Jdk: 1.7.0
Created-By: Apache Maven 3.0.4
Implementation-Build: 1.0.4
Main-Class: a1s.client.App
Archiver-Version: Plexus Archiver
```

Как видно из вывода был собран jar-файл `testbuildnumber-1.0.4.jar` с указанием номера версии и build'а в имени файла и в файле манифеста внутри jar-архива.

### Генерация номера build'а с привязкой ко времени

Добавим в качестве номера build'а текущую дату (в формате yyyy_MM_dd_HH_mm_ss ), для этого добавим следующую настройку:

```xml
<format>${project.version}.{0,date,yyyy_MM_dd_HH_mm_ss}</format>
```

Соберём проект:
```
$ mvn clean install
$ ls target/
classes  libs  surefire  surefire-reports  testbuildnumber-1.0.2012_12_19_19_48_51.jar  test-classes
```

### Генерация сложного номера build'а

Возможно объединять текущий timestamp и инкрементальный buildnumber.

```xml
<format>${project.version}.{0,number}.{1,date,yyyyMMddHHmmss}</format>
<items>
	<item>buildNumber0</item>
	<item>timestamp</item>
</items>
```

```
$ mvn clean install
$ ls target/
classes  libs  surefire  surefire-reports  testbuildnumber-1.0.1.20121219201648.jar  test-classes
```

### Форматирование номера build'а

Maven buildnumber plugin использует [MessageFormat](http://docs.oracle.com/javase/1.4.2/docs/api/java/text/MessageFormat.html) для обработки свойств, поэтому возможно форматировать свойства в соответствии с правилами.

Например,
 * генерация текущей даты номера build'а `<format>{0,date,yyyyMMdd}</format>`
 * генерация текущей даты номера build'а `<format>{0,date,yyyyMMddHHiiss}</format>`

### Генерация различных номеров build'а для названия и свойства в JAR-файле

Допустим необходимо сгенерировать 2 разных номера для названия JAR-файла и для свойства в манифесте.

Для этого необходимо разделить генерацию buildnumber'ов по разделам execution разделим buildnumber для имени файла и builddate для свойства в манифесте.

Изменим параметр задания свойства в манифесте:
```xml
<manifestEntries>
	<Implementation-Build>${buildNumber} at ${buildDate}</Implementation-Build>
</manifestEntries>
```

и добавим генерацию 2-х buildnumber'ов:
```xml
<executions>
	<execution>
		<id>buildNumber</id>
		<phase>validate</phase>
		<goals>
			<goal>create</goal>
		</goals>
		<configuration>
			<buildNumberPropertyName>buildNumber</buildNumberPropertyName>
			<format>${project.version}.{0,number}</format>
			<items>
				<item>buildNumber0</item>
			</items>
		</configuration>
	</execution>
	<execution>
		<id>buildDate</id>
		<phase>validate</phase>
		<goals>
			<goal>create</goal>
		</goals>
		<configuration>
			<buildNumberPropertyName>buildDate</buildNumberPropertyName>
			<format>{0,date,yyyy-MM-dd HH:mm:ss}</format>
			<items>
				<item>timestamp</item>
			</items>
		</configuration>
	</execution>
</executions>
```

соберём проект

```
$ mvn clean install
$ ls target/
classes  libs  surefire  surefire-reports  testbuildnumber-1.0.4.jar  test-classes
$ unzip -p target/testbuildnumber-1.0.4.jar META-INF/MANIFEST.MF
Manifest-Version: 1.0
Built-By: wiz
Build-Jdk: 1.7.0
Created-By: Apache Maven 3.0.4
Implementation-Build: 1.0.4 at 2012-12-19 20:24:25
Main-Class: a1s.client.App
Archiver-Version: Plexus Archiver
```

в мя файла добавлен номер build'а, а в манифест полная строка с датой билда.