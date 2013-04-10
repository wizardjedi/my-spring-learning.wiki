### Использование Spring для работы с базой данных через JPA

Первоначально создадим пустой проект Maven и добавим зависимости от Spring 3.1.3.

Добавим в свойства версию Spring.

pom.xml
```xml
<properties>
    <spring.framework.version>3.1.3.RELEASE</spring.framework.version>
</properties>
```

Добавим зависимости от соответствующей версии Spring.

```xml
<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-core</artifactId>
	<version>${spring.framework.version}</version>
</dependency>

<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-beans</artifactId>
	<version>${spring.framework.version}</version>
</dependency>

<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-context</artifactId>
	<version>${spring.framework.version}</version>
</dependency>
```

Создадим пустой файл конфигурации приложения `src/main/resources/app-context.xml`

app-context.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
	   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	   xmlns:p="http://www.springframework.org/schema/p"
	   xmlns:c="http://www.springframework.org/schema/c"
	   xmlns:context="http://www.springframework.org/schema/context"
	   xmlns:util="http://www.springframework.org/schema/util"
	   xsi:schemaLocation="http://www.springframework.org/schema/beans
			http://www.springframework.org/schema/beans/spring-beans.xsd
			http://www.springframework.org/schema/context
			http://www.springframework.org/schema/context/spring-context.xsd
			http://www.springframework.org/schema/util 
			http://www.springframework.org/schema/util/spring-util.xsd
">

</beans>
```

Так как будет рассмотрена работа с базой данных, то необходимо добавить зависимости для Spring-JDBC и Spring-ORM в проект

pom.xml
```xml
<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-jdbc</artifactId>
	<version>${spring.framework.version}</version>
</dependency>

<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-orm</artifactId>
	<version>${spring.framework.version}</version>
</dependency>
```

### Описание подключения к базе данных

В качестве поставщика подключения к базе данных выбран jdbc.
Соответственно, создадим бин поставщика данных, который будет отвечать за подключение.
 
app-context.xml
```xml
<bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource" />
```

В качестве базы данных используется MYSQL. Добавим конектор к mysql.

pom.xml
```xml
<properties>
    <mysql.connector.version>5.1.21</mysql.connector.version>
</properties>
```

Добавим в зависимости библиотеку коннектора к mysql.
pom.xml
```xml
<dependency>
	<groupId>mysql</groupId>
	<artifactId>mysql-connector-java</artifactId>
	<version>${mysql.connector.version}</version>
</dependency>
```

Пропишем параметры подключения к БД и используемый драйвер.

app-context.xml
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:p="http://www.springframework.org/schema/p"
	xmlns:c="http://www.springframework.org/schema/c"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:util="http://www.springframework.org/schema/util"
	xmlns:jdbc="http://www.springframework.org/schema/jdbc"
	xsi:schemaLocation="http://www.springframework.org/schema/jdbc http://www.springframework.org/schema/jdbc/spring-jdbc-3.1.xsd
		http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
		http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util.xsd
		http://www.springframework.org/schema/jdbc http://www.springframework.org/schema/jdbc/spring-jdbc.xsd		
		http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd">
	
	<bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
		<property name="driverClassName" value="com.mysql.jdbc.Driver" />
		<property name="url" value="jdbc:mysql://localhost/test" />
		<property name="username" value="root" />
		<property name="password" value="123654789" />
	</bean>

</beans>
```

### Создание менеджера сущностей для JPA

В качестве менеджера сущностей создадим бин `emf` типа `org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean`.
И укажем бин `dataSource` в качестве поставщика данных. 

app-context.xml
```xml
<bean id="emf" class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean">
	<property name="dataSource" ref="dataSource" />
</bean>
```

### Настройка параметров менеджера сущностей

Для полноценной работы менеджера сущностей необходимо указать:
* `dataSource` - источник данных
* `packagesToScan` - пакеты, в которых будет осуществлён поиск классов с описанием сущностей
* `jpaVendorAdapter` - адаптер поставщика

Кроме того, необходимо указать, что в качестве постащика будет использован адаптер к Hibernate, и настроить параметры Hibernate(отображение SQL в логах, использование Mysql и диалекта MySQL для запросов).

app-context.xml
```xml
<bean id="emf" class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean">
	<property name="dataSource" ref="dataSource" />
	<property name="packagesToScan" value="a1s.learn" />
	<property name="jpaVendorAdapter">
		<bean class="org.springframework.orm.jpa.vendor.HibernateJpaVendorAdapter">
			<property name="showSql" value="true" />
			<property name="database" value="MYSQL" />
			<property name="databasePlatform" value="org.hibernate.dialect.MySQL5Dialect" />
		</bean>
	</property>
</bean>
```

Так как в качестве поставщика постоянства используется Hibernate необходимо добавить Hibernate к зависимостям проекта.

Объявим свойство с версией hibernate.

pom.xml
```xml
<properties>
    <hiberate.version>4.1.7.Final</hiberate.version>
    <hibernate.annotation.version>3.5.6-Final</hibernate.annotation.version>
</properties>
```
А теперь собственно зависимости.

pom.xml
```xml
<dependency>
	<groupId>org.hibernate</groupId>
	<artifactId>hibernate-core</artifactId>
	<version>${hiberate.version}</version>
</dependency>
            
<dependency>
	<groupId>org.hibernate</groupId>
	<artifactId>hibernate-annotations</artifactId>
	<version>${hibernate.annotation.version}</version>
</dependency>

<dependency>
	<groupId>org.hibernate</groupId>
	<artifactId>hibernate-entitymanager</artifactId>
	<version>${hiberate.version}</version>
</dependency>
```

### Создание интерфейса для DAO

Создадим в a1.learn.dao и интерфейс к DAO.

BaseDAO.java
```java
package a1s.learn.dao;

import java.util.List;

public interface BaseDAO<T> {
	public List<T> findAll();
}
```

Создадим класс DAO для получения списка пользователей.

UserDAO.java
```java
package a1s.learn.dao;

import a1s.learn.domain.User;
import java.util.List;
import javax.persistence.EntityManager;
import javax.persistence.PersistenceContext;
import org.springframework.stereotype.Repository;

@Repository
public class UserDAO implements BaseDAO<User> {
	@PersistenceContext
	protected EntityManager emf;
	
	public List<User> findAll(){
		return emf.createQuery("from Users u").getResultList();
	}
}
```

Аннотация `@Repository` - указывает на то, что класс является репозиторием доступа к данным.
Аннотация `@PersistenceContext` - указывает на необходимость внедрения persistence контекста(entity manager).

Теперь опишем сущность пользователя.

```java
package a1s.learn.domain;

import java.io.Serializable;
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.Id;
import javax.persistence.Table;

@Entity(name="Users")
@Table(name="users")
public class User implements Serializable {
	@Id
	@Column(name="id")
	protected long id;

	@Override
	public String toString() {
		return "User{" + "id=" + id + ", name=" + name + '}';
	}

	public void setId(long id) {
		this.id = id;
	}

	public void setName(String name) {
		this.name = name;
	}
	
	@Column(name="name")
	protected String name;
}
```

Рассмотрим используемые аннотации:
* `@Entity(name="Users")` - указывает на создание сущности `Users`
* `@Table(name="users")` - указывает, что используется таблица с именем `users`
* `@Id` - указывает, что поле является идентификатором
* `@Column(name="id")` - указывает, что поле моделируется колонкой `id` в базе данных 

Добавляем процессор для инъекции emf в `app-context.xml`

app-context.xml
```xml
<bean class="org.springframework.orm.jpa.support.PersistenceAnnotationBeanPostProcessor" />
```

Создаздим объект дао через контекст

app-context.xml
```xml
<bean id="userDao" class="a1s.learn.dao.UserDAO" />
```

App.java
```java
package a1s.learn;

import a1s.learn.dao.UserDAO;
import a1s.learn.domain.User;
import java.util.List;
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class App 
{
    public static void main( String[] args )
    {
        ApplicationContext ctx = (ApplicationContext)new ClassPathXmlApplicationContext("app-context.xml");
	
		UserDAO dao=(UserDAO)ctx.getBean("userDao");
		List<User> users = dao.findAll();
		
		for(User u:users) {
			System.out.println(u.toString());
		}
	}
}
```

Вывод на консоль:
```
INFO: Pre-instantiating singletons in org.springframework.beans.factory.support.DefaultListableBeanFactory@10b2fd9: defining beans [dataSource,emf,userDao,org.springframework.orm.jpa.support.PersistenceAnnotationBeanPostProcessor#0]; root of factory hierarchy
Hibernate: select user0_.id as id0_, user0_.name as name0_ from users user0_
User{id=1, name=Pushkin}
User{id=2, name=Tolstoy}
```

### Задание типа при генерации полей для таблицы

В составе аннотации @Column есть свойство для задания свойств при генерации колонок таблицы.

Добавим к проекту библиотеку joda-time и объявим одно из полей как DateTime из пакета joda-time. Если не применить никаких преобразований, то при генерации будет создано поле типа tinyint, но не желаемый datetime.

Перепишем аннотацию для генерации верных типов у таблиц:
```java
@Column(name="delete_date",columnDefinition="datetime NULL")	
protected DateTime deleteDate;
```

### Создание "примесей" для сущностей

В составе множества сущностей есть поля, которые мигрируют от сущности к сущносте. Например, поля, которые отвечают за активность, удалённость элемента или дату удаления.

Для создания таких сущностей можно использовать аннотации `@Embeddable` и `@Embedded`.

Создадим примесь для полей активности, удалённости и даты удаления.

Для этого объявим класс `EmbeddableCommonProperties` с необходимыми полями и необходимыми методами.

```java
package a1s.learn.domain;

import javax.persistence.Column;
import javax.persistence.Embeddable;
import org.joda.time.DateTime;

@Embeddable
public class EmbeddableCommonProperties {
	@Column(name="active")
	protected boolean active;
	
	@Column(name="deleted")
	protected boolean deleted;
	
	@Column(name="delete_date",columnDefinition="datetime NULL")	
	protected DateTime deleteDate; 

	public boolean isActive() {
		return active;
	}

	public boolean isDeleted() {
		return deleted;
	}

	public DateTime getDeleteDate() {
		return deleteDate;
	}

	public void setActive(boolean active) {
		this.active = active;
	}

	public void setDeleted(boolean deleted) {
		this.deleted = deleted;
	}

	public void setDeleteDate(DateTime deleteDate) {
		this.deleteDate = deleteDate;
	}
	
}
```

Теперь в классе, в который будут добавляться свойства, пропишем использование этого класса (в класс `User`).

```java
@Embedded
protected EmbeddableCommonProperties properties;
```

Дополнительно пропишем делегирующие методы для установки соответствующих свойств.

```java
public boolean isActive() {
	return properties.isActive();
}

public boolean isDeleted() {
	return properties.isDeleted();
}

public void setActive(boolean active) {
	properties.setActive(active);
}

public void setDeleted(boolean deleted) {
	properties.setDeleted(deleted);
}
```

Кроме написания делегирующих методов необходимо написать код инициализации "примеси".

В нашем случае будем считать, что по умолчанию наш объект активен(`active=true`) и не удалён(`delete=false` и `delete_date=null`);

Пропишем соответствующие изменения в код класса `EmbeddableCommonProperties`.

EmbeddableCommonProperties.java
```java
@Embeddable
public class EmbeddableCommonProperties {
	@Column(name="active")
	protected boolean active=true;
	
	@Column(name="deleted")
	protected boolean deleted=false;
	
	@Column(name="delete_date",columnDefinition="datetime NULL")	
	protected DateTime deleteDate=null; 
	...
}
```

и пропишем инициализацию в класс `User`.

User.java
```java
public class User implements Serializable {
	public User() {
		properties = new EmbeddableCommonProperties();
	}
	...
}
```

Теперь делегирующие методы не будут вызывать исключение `NullPointerException`.

### Состояния объектов и жизненный цикл сущностей

Объекты сущностей могут быть в нескольких состояниях, которые влияют на поведение JPA при работе.

Cостояния сущности:
* `new` - новый объект, у которого ещё нет Primary Key
* `attached` - объект, под управлением `EntityManager` 
* `dettached` - объект представляет собой DTO и не находится под управлением `EntityManager`
* `removed` - объект удалён
* `persistent` - объект сохранён в базе данных

Диаграмма переходов между состояниями представлена на рисунке:

![States of entity beans](http://docs.oracle.com/html/E24396_01/img/ejb3-state-transitions.png)

Источник: [Entity Lifecycle Management](http://docs.oracle.com/html/E24396_01/ejb3_overview_em_lifecycle.html)

Рассмотрим состояния подробнее:
**Состояние NEW**
После создания объекта сущности, например, с помощью оператора `new`, объект находится в состоянии `NEW`. Для сохранения объекта в БД необхдимо перевести объект в состояние `managed` или `persistent` для этого необходимо выполнить метод `EntityManager::persist()`. После выполнения данной операции объект сохраняется в БД.

У объектов в данном состоянии ещё не проставлен primary key.

**Состояние MANAGED или ATTACHED**
В данном состоянии находятся объекты, которые получены из БД, например, с помощью метода `EntityManaged:find()`,а также detached-объекты над которыми выполнен метод `EntityManager::merge()`

При фиксации транзакции изменения сделанные в этих объектах будут перенесены в БД и объект перейдёт в состояние `persistent`.

**Состояние DETTACHED**
В данном состоянии находятся объекты, которые вышли за пределы транзакции.

**Состояние REMOVED**
В данном состоянии находятся объекты, над которыми была выполнена операция `EntityManager::remove()`, но данные объекты ещё есть в БД.

Удаление происходит при фиксации транзакции.

**Состояние PERSISTENT**
Объект сохранён в БД и изменений в объект не вносилось.

### Методы, используемые для CRUD над сущностями

* `EntityManager::find`
* `EntityManager::merge`
* `EntityManager::persist`
* `EntityManager::remove`
* `EntityManager::createQuery`

Рассмотрим основные методы с базовыми наборами аргументов (подробнее можно прочитать в документации к [javax.persistence.EntityManager](http://docs.oracle.com/javaee/6/api/javax/persistence/EntityManager.html)).

**`EntityManager::find(Class<T> entityClass, Object primaryKey);`** - получение объекта класса `T` из БД по первичному ключу.

**`EntityManager::merge(T entity);`** - ввод сущности класса `T` в контекст постоянства.

**`EntityManager::persist(Object entity);`** - сохранение сущности в БД (make entity managed and persistent).

**`EntityManager::remove(Object entity);`** - удаление сущности.

**`EntityManager::createQuery(String qlString);`** - создание объекта запроса из текста запроса на языке JPQL (Java Persistence Query Language).

### Использование сервисов

Наряду с объектами доступа к данным (DAO) в приложении так же принято выделять слой сервисов, который осуществляет реализацию всей бизнес логики и использует в своей работе вызовы методов из DAO.

Сервисы в spring аннотириуются с помощью аннотации `@Service`. В качестве параметра в аннотацию возможно передать имя сервиса, чтобы иметь возможность внедрять эти зависимости по имени через `@Resource`.

Создадим просто сервис работы с пользователями и внедрим `UserDAO` с использованием аннотации `@Autowired`.

UserService.java
```java
package a1s.learn.service;

import a1s.learn.dao.UserDAO;
import a1s.learn.domain.User;
import java.util.List;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service("UserService")
public class UserService {
	@Autowired
	protected UserDAO dao;

	public void setDao(UserDAO dao) {
		this.dao = dao;
	}
		
	public List<User> findAll()
	{
		return this.dao.findAll();
	}
}
```

Теперь изменим получение сервиса в `App.java` и `app-context.xml`.

app-context.xml
```xml
<bean id="userService" class="a1s.learn.service.UserService" />
```

App.java
```java
UserService userService=(UserService)ctx.getBean("userService");
				
List<User> users = userService.findAll();
		
for(User u:users) {
	System.out.println(u.toString());
}
```

Для работы аннотации `@Autowired` необходимо включить просмотр и обработку аннотаций типа `@Autowired`. Для этого добавим соответствующую настройку в `app-context.xml` для просмотра классов из пакета `a1s.learn`.

app-context.xml
```xml
<context:component-scan base-package="a1s.learn"/>
```

### Использование менеджера транзакций для работы с данными

В коде, написанном ранее есть один недостаток - невозможность создание объектов и изменение оных.
Для внесения изменений в БД необходимо использование транзакций.

Spring позволяет использовать несколько подходов к работе с транзакциями:
* программно
* декларативно через аннотации
* декларативно через XML

Остановимся на использовании аннотаций для управления транзакциями.

Для начала необходимо объявить бин менеджера транзакций и настроить использование аннотаций.

app-context.xml
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:aop="http://www.springframework.org/schema/aop"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:p="http://www.springframework.org/schema/p"
	xmlns:c="http://www.springframework.org/schema/c"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:util="http://www.springframework.org/schema/util"
	xmlns:tx="http://www.springframework.org/schema/tx"
	xmlns:jdbc="http://www.springframework.org/schema/jdbc"
	xsi:schemaLocation="http://www.springframework.org/schema/jdbc http://www.springframework.org/schema/jdbc/spring-jdbc-3.1.xsd
		http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
		http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util.xsd
		http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx.xsd
		http://www.springframework.org/schema/jdbc http://www.springframework.org/schema/jdbc/spring-jdbc.xsd		
		http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
        http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-3.1.xsd">
	
	<tx:annotation-driven transaction-manager="transactionManager"  />

	<bean id="transactionManager" class="org.springframework.orm.jpa.JpaTransactionManager" />
</beans>
```

Добавили пространство имён `tx`.

app-context.xml
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:tx="http://www.springframework.org/schema/tx"
	...
	xsi:schemaLocation="
	...
	http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx.xsd
	...
	">
...
</beans>
```

Аннотация `@Transactional` применяется к методам класса или классу в целом. Фактически будет создаваться proxy, который и будет выполняться операции `beginTrasaction()` и `commit()` или `rollback()`.

Для создания прокси необходимо  добавить в зависимости библиотеку cglib.

pom.xml
```xml
<properties>
	<cglib.version>2.2.2</cglib.version>
</properties>
```

pom.xml
```xml
<dependency>
	<groupId>cglib</groupId>
	<artifactId>cglib</artifactId>
	<version>${cglib.version}</version>
</dependency>
```

Теперь возможно использовать аннотацию `@Transactional` для аннотирования методов или классов.

Добавим аннотацию к классу `@UserService` для методов `UserService::persist()` и `UserService::findAll()`(в случае с `UserService::find()` добавим настройку только для чтения `readOnly=true` эта аннотация позволит менеджеру транзакций оптимизировать использование транзакций).

UserService.java
```java
package a1s.learn.service;

import a1s.learn.dao.UserDAO;
import a1s.learn.domain.User;
import java.util.List;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service("userService")
@Transactional
public class UserService {
	@Autowired
	protected UserDAO dao;

	public void setDao(UserDAO dao) {
		this.dao = dao;
	}
	
	public void persist(User u)
	{
		this.dao.persist(u);
	}
	
	
	@Transactional(readOnly=true)
	public List<User> findAll()
	{
		return this.dao.findAll();
	}

	public User findById(long i) {
		User u = dao.findById(i);
		System.out.println(u.toString());
		
		return u;
	}
}
```

Теперь в `UserDAO` необходимо добавить метод `UserDAO::persist()`, который будет выполнять сохранение(вставку) в БД.

UserDAO.java
```java
@Repository("userDao")
public class UserDAO implements BaseDAO<User> {
	...
	public void persist(User u)
	{
		User us2 = emf.merge(u);
		
		emf.persist(us2);
	}
}
```

Если объект выходит за пределы транзакции, то объект сущности переходит в состояние `detached`.
Соответственно, для того, чтобы вернуть объект в контекст транзакции необходимы выполнить метод `EntityManager::merge()`, после этого можно выполнять метод `EntityManager::persist()` для сохранения(вставки) объекта в БД.

В случае, если объект находится в состоянии `attached`, то по завершении транзакции данный объект будет сохранён в БД автоматически.

Добавим в сервис метод `UserService::change()`, который будет изменять признак удалённости объекта у пользователя с идентификатором 1.

UserService.java
```java
@Transactional
public void change(){
	User u = dao.findById(1);
	
	u.setDeleted(!u.isDeleted());
}
```

Добавим вызов данного метода в `App.java`.

App.java
```java
UserService userService=(UserService)ctx.getBean("userService");
		
userService.change();
```

Данные в БД до запуска приложения.

```
mysql> select is_deleted from users where id=1;
+------------+
| is_deleted |
+------------+
|          1 |
+------------+
1 row in set (0.00 sec)
```

Данные в БД после выполнения приложения.

```
mysql> select is_deleted from users where id=1;
+------------+
| is_deleted |
+------------+
|          0 |
+------------+
1 row in set (0.00 sec)
```

Таким образом, сохранение объекта в БД осуществляется автоматически, если на момент фиксации транзакции объект находится в состоянии `attached` и были внесены изменения в него.

### Использование JDBC подключения

Возможны случаи, когда необходимо получить доступ непосредство к JDBC подключению, для выполнения специфичных действий, либо для улучшения производительности.

Так как подключение уже есть в контексте, то получаем ссылку на подключение через аннотацию `@Autowired`.

```java
public class UserDAO {
	@Autowired
	protected DataSource dataSource;

	public void batchOp() throws SQLException{
		Statement stmt = dataSource.getConnection().createStatement();
		boolean execute = stmt.execute("SELECT VERSION();");
		ResultSet resultSet = stmt.getResultSet();

		resultSet.first();

		String data = resultSet.getString(1);

		System.out.println(data);
	}
}
```

Вызов данного метода приведёт к выполнению оператора `SELECT VERSION();`.
В консоль выведем версию СУБД.

```
5.5.28-0ubuntu0.12.10.1
```

### Реализация версионности

В JPA есть механизм для выполнения сравнения версий при проведении операций над строками в БД.
Задание поля отведённого для хранения номера версии осуществляется с помощью аннотации `@Version`.

Использование отдельного поля для хранения версии записи позволяет исключить перезапись изменений сделанных где-то ещё.

Таким образом, все запросы на изменение превращаются в запросы вида:
```sql
UPDATE some_table SET column1=VALUE1 WHERE id=PK and version=VERSION;
```

Рассмотрим задание полей для поддержки версионности.

```java
@Version
@Column(name="version")
protected long version;
```

Добавим несколько полей и изменим одну из записей несколько раз.
```
+----+------------------------------------+-----------+------------+-------------+------------+-----------+-----------+---------+
| id | name                               | is_active | is_blocked | delete_date | is_deleted | is_hidden | is_system | version |
+----+------------------------------------+-----------+------------+-------------+------------+-----------+-----------+---------+
|  1 | Alexander Pupkin                   |         1 |          0 | NULL        |          0 |         0 |         0 |       0 |
|  2 | PupkinSat Nov 10 15:57:45 MSK 2012 |         1 |          0 | NULL        |          0 |         0 |         0 |       6 |
|  3 | Alexander Pupkin                   |         1 |          0 | NULL        |          0 |         0 |         0 |       0 |
|  4 | Alexander Pupkin                   |         1 |          0 | NULL        |          0 |         0 |         0 |       0 |
|  5 | Alexander Pupkin                   |         1 |          0 | NULL        |          0 |         0 |         0 |       0 |
|  6 | Alexander Pupkin                   |         1 |          0 | NULL        |          0 |         0 |         0 |       0 |
|  7 | Alexander Pupkin                   |         1 |          0 | NULL        |          0 |         0 |         0 |       0 |
|  8 | Alexander Pupkin                   |         1 |          0 | NULL        |          0 |         0 |         0 |       0 |
+----+------------------------------------+-----------+------------+-------------+------------+-----------+-----------+---------+
```

Столбец `version` содержит номер ревизии записи.

Важно помнить, что при сохранении значения полей сравниваются со старыми значениями и необходимо непосредственное изменение на другое значение, чтобы происходило выполнение запроса `UPDATE`.

### Краткое описание JPQL

**Получение всех объектов**
```
from Users u
```

**Получение объектов по PK**
```
FROM User u WHERE u.id=:id
```

**Получение объектов по свойству объекта**
```
FROM User u WHERE u.property=:val1 and u.property2=:val2
```

### Реализация ассоциаций

Реализуем различные ассоциации на примере предметной области преподавателей, предметов и студентов.

### Ассоциация One-to-One

Не уверен, что это хороший пример :(

Ассоциация One-to-One - самая простая ассоциация, которая может быть представлена, как поле соответствующего типа в объекте или как вынесение части полей в отдельную таблицу.

В нашем примере у преподавателей может быть только 1 предмет, с другой стороны предметов без преподавателей быть не может.

Класс преподавателя:

Teacher.java
```java
@Entity
public class Teacher {
	@Id
	@GeneratedValue(strategy= GenerationType.AUTO)
	protected long id;
	
	@Column
	protected String name;
	
	@OneToOne(mappedBy="teacher")
	protected Subject subject;

	// setter'ы и getter'ы пропущены
}
```

Класс предмета:
Subject.java
```java
@Entity
public class Subject implements Serializable {
	@Column
	protected String name;

	@Id
	@OneToOne
	protected Teacher teacher;

	// setter'ы и getter'ы пропущены
}
```

Рассмотрим описание ассоциации.

Ассоциация один к одному описывается с помощью аннотации `@OneToOne` как в классе преподавателя `Teacher` так и в классе предмета `Subject`. В классе, который не владеет связью в аннотации небходимо указать настройку `mappedBy`. В нашем случае это будет класс `Teacher`.

Сгенерируем таблицы в БД по данным сущностям и посмотрим, что получилось:

```
mysql> show create table Subject\G
*************************** 1. row ***************************
       Table: Subject
Create Table: CREATE TABLE `Subject` (
  `name` varchar(255) DEFAULT NULL,
  `teacher_id` bigint(20) NOT NULL,
  PRIMARY KEY (`teacher_id`),
  KEY `FKF3E2ED0C662D2AA5` (`teacher_id`),
  CONSTRAINT `FKF3E2ED0C662D2AA5` FOREIGN KEY (`teacher_id`) REFERENCES `Teacher` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
1 row in set (0.00 sec)

mysql> show create table Teacher\G
*************************** 1. row ***************************
       Table: Teacher
Create Table: CREATE TABLE `Teacher` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `name` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
1 row in set (0.00 sec)
```

В таблице `Subject` есть поле `teacher_id`, которое является одновременно и PK, и FK, что гарантирует, что могут быть преподаватели без предметов, но предметов без преподавателей не может быть.

TODO пример выборки и сохранения!

### Ассоциация One-to-many

Ассоциация One-to-Many - обычная ассоциация master-detail. В нашей предметной области данная ассоциация будет отображена в отношении преподавателей и студентов. У одного преподавателя может быть несколько студентов.

Ассоциация One-to-Many описывается с помощью аннотаций:
* `@OneToMany` - в главной сущности
* `@ManyToOne` - в дочерней сущности

Как и в предыдущем примере, сущность, которая не владеет связью должна быть описана с использованием свойства `mappedBy` у соответствующей аннотации.

Опишем класс преподавателя. Для имитации множества студентов будем использовать коллекцию `List`.

Тогда описание будет таким:
Teacher.java
```java
@Entity
public class Teacher {
	@Id
	@GeneratedValue(strategy= GenerationType.AUTO)
	protected long id;
	
	@Column
	protected String name;
	
	@OneToMany(mappedBy="teacher", orphanRemoval=true, cascade=CascadeType.ALL)
	protected List<Student> students;
	
	@OneToOne(mappedBy="teacher")
	protected Subject subject;

	// setter'ы и getter'ы пропущены
}
```

Связь One-to-Many описывается как:
```java
@OneToMany(mappedBy="teacher", orphanRemoval=true, cascade=CascadeType.ALL)
protected List<Student> students;
```
преподаватель не владеет связью и поэтому указано свойство `mappedBy=teacher`, которое указывает на название поля в дочернем классе, которое представляет текущую сущность(в нашем случае это будет `Teacher`).

Рассмотрим описание в дочернем классе:
Student.java
```java
@Entity
public class Student {
	@Id
	@GeneratedValue(strategy= GenerationType.AUTO)
	protected long id;
	
	@Column
	protected String name;
	
	@ManyToOne
	protected Teacher teacher;
	
	// setter'ы и getter'ы пропущены
}
```

Так как в `Student` описывается другой конец связи one-to-many, то соответствующее поле помечено как `@ManyToOne`.

```java
@ManyToOne
protected Teacher teacher;
```

Рассмотрим сгенерированные таблицы по данным сущностям:
```
mysql> show create table Teacher\G
*************************** 1. row ***************************
       Table: Teacher
Create Table: CREATE TABLE `Teacher` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `name` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
1 row in set (0.00 sec)

mysql> show create table Student\G
*************************** 1. row ***************************
       Table: Student
Create Table: CREATE TABLE `Student` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `name` varchar(255) DEFAULT NULL,
  `teacher_id` bigint(20) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKF3371A1B662D2AA5` (`teacher_id`),
  CONSTRAINT `FKF3371A1B662D2AA5` FOREIGN KEY (`teacher_id`) REFERENCES `Teacher` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
1 row in set (0.00 sec)
```

В таблицах созданы все необходимые ключи для поддержки связи.

TODO пример выборки и сохранения!

### Ассоциация Many-to-Many

Ассоциация Many-to-Many - наиболее общая из всех ассоциаций. В нашем случае примером такой ассоциации будут служить отношение студентов `Student` и институтов `University` (в одном институте может быть много студентов, студент может относиться к нескольким институтам).

Ассоциация many-to-many описывается с использованием аннотации `@ManyToMany` и указания таблицы для связи.

Рассмотрим описание класса студента.
Student.java
```java
@Entity
public class Student {
	@Id
	@GeneratedValue(strategy= GenerationType.AUTO)
	protected long id;
	
	@Column
	protected String name;
	
	@ManyToOne
	protected Teacher teacher;

	@ManyToMany
	@JoinTable(
			name="student_university",
			joinColumns=@JoinColumn(name="student_id"), 
			inverseJoinColumns=@JoinColumn(name="university_id")
	)
	protected List<University> universities;

	// setter'ы и getter'ы пропущены
}
```

Список институтов аннотирован с помощью `@ManyToMany`, что свидетельствует о типе связи many-to-many.
Далее следует аннотация (`@JoinTable`), которая настраивает таблицу и поля для связи.

Параметр `name` в `@JoinTable` указывает название таблицы для связи (в нашем случае `student_university`).
Параметр `joinColumns` указывает на поля, которые используются для прямой связи (являются идентификаторами текущей сущности, т.е. студента `student_id`).
Параметр `inverseJoinColumns` указывает на поля, которые используются для обратной связи (идентификатор университета `university_id`).
Для указания столбцов связи из таблицы используется аннотация `@JoinColumn`.

Сущность университета будет описана "зеркально".
University.java
```java
@Entity
public class University {
	@Id
	@GeneratedValue(strategy=GenerationType.AUTO)
	protected long id;
	
	@Column
	protected String name;
	
	@ManyToMany
	@JoinTable(
			name="student_university",
			joinColumns=@JoinColumn(name="university_id"), 
			inverseJoinColumns=@JoinColumn(name="student_id")
	)
	protected List<Student> students;

	// setter'ы и getter'ы пропущены
}
```

Рассмотрим сгенерированные таблицы и их описание.

```
mysql> show create table Student\G
*************************** 1. row ***************************
       Table: Student
Create Table: CREATE TABLE `Student` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `name` varchar(255) DEFAULT NULL,
  `teacher_id` bigint(20) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKF3371A1B662D2AA5` (`teacher_id`),
  CONSTRAINT `FKF3371A1B662D2AA5` FOREIGN KEY (`teacher_id`) REFERENCES `Teacher` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
1 row in set (0.00 sec)

mysql> show create table University\G
*************************** 1. row ***************************
       Table: University
Create Table: CREATE TABLE `University` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `name` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
1 row in set (0.00 sec)

mysql> show create table student_university\G
*************************** 1. row ***************************
       Table: student_university
Create Table: CREATE TABLE `student_university` (
  `student_id` bigint(20) NOT NULL,
  `university_id` bigint(20) NOT NULL,
  KEY `FK6D549B125591E005` (`student_id`),
  KEY `FK6D549B12811AEEEF` (`university_id`),
  CONSTRAINT `FK6D549B12811AEEEF` FOREIGN KEY (`university_id`) REFERENCES `University` (`id`),
  CONSTRAINT `FK6D549B125591E005` FOREIGN KEY (`student_id`) REFERENCES `Student` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
1 row in set (0.00 sec)
```

TODO пример выборки и сохранения!

### Представление перечислений в БД

TODO!
@Enumerated

### Представление списков, множеств в БД

TODO!

### Сортировка коллекций связей 

@OrderBy
@OrderColumn
TODO!

### Получение lazy-коллекций

TODO!
```xml
<property name="jpaProperties">
	<props>
		<prop key="hibernate.enable_lazy_load_no_trans">true</prop>
	</props>
</property>
```

### Вычисляемые поля

```@Formula()```

### работа с коллекциями

```@ElementCollection```

### Использование пула соединений с БД

TODO!

### Кэширование объектов

TODO!

### Кэширование запросов

TODO!

### Аудит изменений

TODO!

### Использование Hibernate Criteria совместно с JPA

TODO!