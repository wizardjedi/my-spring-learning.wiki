Twitter Cloudhopper - это набор библиотек для работы с SMPP (Short message pear to pear), GSM, кодировками и т.д.

Набор библиотек располагается в репозиториях:
 * https://github.com/twitter/cloudhopper-smpp
 * https://github.com/twitter/cloudhopper-commons-util
 * https://github.com/twitter/cloudhopper-commons-charset
 * https://github.com/twitter/cloudhopper-commons-gsm

Данные библиотеки присутствуют в основном репозитории Maven.

В качестве SMPP-сервера будем использовать SMPPsim от Selenium Software http://www.seleniumsoftware.com/downloads.html

Базовый репозиторий с зависимостями для Cloud hopper можно скачать здесь: https://github.com/wizardjedi/my-spring-learning/tree/pres_0_9_0 (ветка pres_0_9_0)

# Создание простейшего SMPP-клиента

Создадим простой SMPP-клиент, который будет уметь создавать подключение к SMPP-сервера и отправлять одно сообщение с помощью пакета SUBMIT_SM.

Репозиторий проекта расположен по адресу https://github.com/wizardjedi/my-spring-learning/tree/pres_0_9_1 (ветка pres_0_9_1) на основе базового приложения для Cloud hopper.

Для начала создадим основной класс приложения.

```App.java
package com.a1systems;

public class App {
	public static void main(String[] args) {
		
	}
}
```

Для проведения тестов необходимо, чтобы SMPPsim был запущен. Скачаем SMPPsim и распакуем архив в какую-нибудь директорию.

В дистрибутиве SMPPsim уже сделаны базовые настройки.

Посмотрим настройки для SystemID и паролей пользователей.

```
$ cat conf/smppsim.props | grep -P '(SYSTEM_IDS|PASSWORDS)'
SYSTEM_IDS=smppclient1,smppclient2
PASSWORDS=password,password
```

В SMPPsim созданы 2 пользователя с данными авторизации `smppclient1 / password` и `smppclient2 / password`.

Запустим SMPPsim.

```
$ sudo ./startsmppsim.sh 
SMPPSim is starting....
2013.06.12 11:47:19 127 INFO    1 ==============================================================
2013.06.12 11:47:19 677 INFO    1 =  SMPPSim Copyright (C) 2006 Selenium Software Ltd
2013.06.12 11:47:19 677 INFO    1 =  SMPPSim comes with ABSOLUTELY NO WARRANTY; for details
2013.06.12 11:47:19 677 INFO    1 =  read the license.txt file that was included in the SMPPSim distribution
2013.06.12 11:47:19 677 INFO    1 =  This is free software, and you are welcome to redistribute it under
2013.06.12 11:47:19 677 INFO    1 =  certain conditions; Again, see license.txt for details or read the GNU
```

После запуска становится доступной WEB-консоль SMPPsim по адресу: http://127.0.0.1:88/

В данный момент мы будем пользоваться только классами по умолчанию.

Создадим SMPP-клиент.

```java
DefaultSmppClient client = new DefaultSmppClient();
```

SMPP-клиент - это основной объект для подключения в SMPP-серверу. У данного объекта есть метод `bind(SmppSessionConfiguration sessionConfiguration)`, в который необходимо передать данные конфигурации.

Установим параметры для сессии: хост, порт, тип подключения (BIND_TRANSCEIVER), system id и пароль.

```java
SmppSessionConfiguration sessionConfig = new SmppSessionConfiguration();

sessionConfig.setType(SmppBindType.TRANSCEIVER);
sessionConfig.setHost("127.0.0.1");
sessionConfig.setPort(2775);
sessionConfig.setSystemId("smppclient1");
sessionConfig.setPassword("password");
```

После того как были установлены данные конфигурации можно провести операцию `bind`.
Метод `bind` может генерировать ряд исключений, которые необходимо обработать. В нашем случае, вся обработка будет сводиться к печати исключения на консоль. В качестве результата, в случае успешной попытки bind'а, smpp-клиент возвращает объект сессии, в рамках которой и можно посылать PDU.

```java
try {
	SmppSession session = client.bind(sessionConfig);
} catch (SmppTimeoutException ex) {
	Logger.getLogger(App.class.getName()).log(Level.SEVERE, null, ex);
} catch (SmppChannelException ex) {
	Logger.getLogger(App.class.getName()).log(Level.SEVERE, null, ex);
} catch (SmppBindException ex) {
	Logger.getLogger(App.class.getName()).log(Level.SEVERE, null, ex);
} catch (UnrecoverablePduException ex) {
	Logger.getLogger(App.class.getName()).log(Level.SEVERE, null, ex);
} catch (InterruptedException ex) {
	Logger.getLogger(App.class.getName()).log(Level.SEVERE, null, ex);
}
```


После того как сессия создана можно приступать к отправке сообщения. Для создания объекта сообщения реализуем метод `createSubmitSm`, который будет собирать SubmitSm в соответствии с переданными параметрами.

Тогда отправка сообщения будет иметь вид:
```java
SubmitSm sm = createSubmitSm("Test", "79111234567", "Привет землянин!", "UCS-2");

session.submit(sm, TimeUnit.SECONDS.toMillis(60));
```

`createSubmitSm` создаёт объект типа `SubmitSm`: в качестве имени отправителя используется строка `Test`, в качестве получателя `79111234567`, а текст сообщения (`Привет землянин!`) будет закодирован в кодировке UCS2.

Таймаут на операцию submit установим равным 60 секундам.

Рассмотрим метод `createSubmitSm`.

```java
public static SubmitSm createSubmitSm(String src, String dst, String text, String charset) throws SmppInvalidArgumentException {
	SubmitSm sm = new SubmitSm();

	// For alpha numeric will use
	// TON=5
	// NPI=0
	sm.setSourceAddress(new Address((byte)5, (byte)0, src));

	// For national numbers will use
	// TON=1
	// NPI=1
	sm.setDestAddress(new Address((byte)1, (byte)1, dst));

	// Set datacoding to UCS-2
	sm.setDataCoding((byte)8);

	// Encode text
	sm.setShortMessage(CharsetUtil.encode(text, charset));

	return sm;
}
```

После отправки сообщения необходимо корректно завершить сессию и закрыть клиент.

```java
TimeUnit.SECONDS.sleep(10);

session.close();
session.destroy();

client.destroy();
```

Теперь добавим вывод сообщений на консоль об операциях.

Результирующий `App.java` будет выглядеть так:
```java
package com.a1systems;

import com.cloudhopper.commons.charset.CharsetUtil;
import com.cloudhopper.smpp.SmppBindType;
import com.cloudhopper.smpp.SmppSession;
import com.cloudhopper.smpp.SmppSessionConfiguration;
import com.cloudhopper.smpp.impl.DefaultSmppClient;
import com.cloudhopper.smpp.pdu.SubmitSm;
import com.cloudhopper.smpp.type.Address;
import com.cloudhopper.smpp.type.RecoverablePduException;
import com.cloudhopper.smpp.type.SmppBindException;
import com.cloudhopper.smpp.type.SmppChannelException;
import com.cloudhopper.smpp.type.SmppInvalidArgumentException;
import com.cloudhopper.smpp.type.SmppTimeoutException;
import com.cloudhopper.smpp.type.UnrecoverablePduException;
import java.util.concurrent.TimeUnit;
import java.util.logging.Level;
import java.util.logging.Logger;

public class App {
	public static void main(String[] args) {
		DefaultSmppClient client = new DefaultSmppClient();

		SmppSessionConfiguration sessionConfig = new SmppSessionConfiguration();

		sessionConfig.setType(SmppBindType.TRANSCEIVER);
		sessionConfig.setHost("127.0.0.1");
		sessionConfig.setPort(2775);
		sessionConfig.setSystemId("smppclient1");
		sessionConfig.setPassword("password");

		try {
			SmppSession session = client.bind(sessionConfig);

			SubmitSm sm = createSubmitSm("Test", "79111234567", "Привет землянин!", "UCS-2");

			System.out.println("Try to send message");

			session.submit(sm, TimeUnit.SECONDS.toMillis(60));

			System.out.println("Message sent");

			System.out.println("Wait 10 seconds");

			TimeUnit.SECONDS.sleep(10);

			System.out.println("Destroy session");

			session.close();
			session.destroy();

			System.out.println("Destroy client");

			client.destroy();

			System.out.println("Bye!");
		} catch (SmppTimeoutException ex) {
			Logger.getLogger(App.class.getName()).log(Level.SEVERE, null, ex);
		} catch (SmppChannelException ex) {
			Logger.getLogger(App.class.getName()).log(Level.SEVERE, null, ex);
		} catch (SmppBindException ex) {
			Logger.getLogger(App.class.getName()).log(Level.SEVERE, null, ex);
		} catch (UnrecoverablePduException ex) {
			Logger.getLogger(App.class.getName()).log(Level.SEVERE, null, ex);
		} catch (InterruptedException ex) {
			Logger.getLogger(App.class.getName()).log(Level.SEVERE, null, ex);
		} catch (RecoverablePduException ex) {
			Logger.getLogger(App.class.getName()).log(Level.SEVERE, null, ex);
		}
	}

	public static SubmitSm createSubmitSm(String src, String dst, String text, String charset) throws SmppInvalidArgumentException {
		SubmitSm sm = new SubmitSm();

		// For alpha numeric will use
		// TON=5
		// NPI=0
		sm.setSourceAddress(new Address((byte)5, (byte)0, src));

		// For national numbers will use
		// TON=1
		// NPI=1
		sm.setDestAddress(new Address((byte)1, (byte)1, dst));

		// Set datacoding to UCS-2
		sm.setDataCoding((byte)8);

		// Encode text
		sm.setShortMessage(CharsetUtil.encode(text, charset));

		return sm;
	}
}
```

Запустим проект и посмотрим на вывод:
```
$ mvn clean compile exec:java -Dexec.mainClass=com.a1systems.App
...
Try to send message
Message sent
Wait 10 seconds
Destroy session
Destroy client
Bye!
...
```

Данный текст свидетельствует о том, что сообщение было отправлено, на отправку был получен положительный SUBMIT_SM_RESP, сессия была закрыта и smpp-клиент был закрыт успешно.

В консоле SMPPsim можно увидеть следующие строки:
```
2013.06.12 13:02:11 244 INFO    14 : Standard SUBMIT_SM:
2013.06.12 13:02:11 244 INFO    14 Hex dump (80) bytes:
2013.06.12 13:02:11 244 INFO    14 00000050:00000004:00000000:00000002:
2013.06.12 13:02:11 245 INFO    14 00050054:65737400:01013739:31313132:
2013.06.12 13:02:11 245 INFO    14 33343536:37000000:00000000:00080020:
2013.06.12 13:02:11 245 INFO    14 041F0440:04380432:04350442:00200437:
2013.06.12 13:02:11 245 INFO    14 0435043C:043B044F:043D0438:043D0021:
2013.06.12 13:02:11 245 INFO    14 
2013.06.12 13:02:11 246 INFO    14 cmd_len=80,cmd_id=4,cmd_status=0,seq_no=2,service_type=,source_addr_ton=5
2013.06.12 13:02:11 246 INFO    14 source_addr_npi=0,source_addr=Test,dest_addr_ton=1,dest_addr_npi=1
2013.06.12 13:02:11 246 INFO    14 dest_addr=79111234567,esm_class=0,protocol_ID=0,priority_flag=0
2013.06.12 13:02:11 246 INFO    14 schedule_delivery_time=,validity_period=,registered_delivery_flag=0
2013.06.12 13:02:11 246 INFO    14 replace_if_present_flag=0,data_coding=8,sm_default_msg_id=0,sm_length=32
2013.06.12 13:02:11 246 INFO    14 short_message=@825B 75<;O=8=!
2013.06.12 13:02:11 247 INFO    14  
2013.06.12 13:02:11 247 INFO    14 Validity period is not set: defaulting to 5 minutes from now
2013.06.12 13:02:11 247 INFO    14 Generated default validity period=130612130711000+
2013.06.12 13:02:11 248 INFO    14 :SUBMIT_SM_RESP:
2013.06.12 13:02:11 248 INFO    21 Assessing state of 1 messages in the OutboundQueue
2013.06.12 13:02:11 248 INFO    14 Hex dump (18) bytes:
2013.06.12 13:02:11 248 INFO    14 00000012:80000004:00000000:00000002:
2013.06.12 13:02:11 248 INFO    14 3300
2013.06.12 13:02:11 249 INFO    14 cmd_len=0,cmd_id=-2147483644,cmd_status=0,seq_no=2,message_id=3
```

Что свидетельствует об успешной обработке сообщения SMPPsim'ом.

# Добавление логирования событий

Cloudhopper уже содержит в себе логирование операций через slf4j, поэтому для включения логирования достаточно добавить в зависимости slf4j и logback.

pom.xml
```xml
<properties>
	<slf4j.version>1.7.5</slf4j.version>
	<logback.version>1.0.13</logback.version>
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
</dependencies>
```

logbacl.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
	<contextListener class="ch.qos.logback.classic.jul.LevelChangePropagator">
		<resetJUL>true</resetJUL>
	</contextListener>
 
	<jmxConfigurator />
 
	<appender name="console" class="ch.qos.logback.core.ConsoleAppender">
		<encoder>
			<pattern>%.-19date;%.-1level;%logger;%msg%n</pattern>
		</encoder>
	</appender>
 
	<logger name="org.springframework" level="info" />
 
	<root level="debug">
		<appender-ref ref="console" />
	</root>
</configuration>
```

Перезапустим приложение и посмотри на вывод.

```
$ mvn clean compile exec:java -Dexec.mainClass=com.a1systems.App
...
2013-06-12 13:19:02;W;com.cloudhopper.smpp.impl.DefaultSmppClient;Session configuration did not have a name set - skipping threadRenamer in pipeline
2013-06-12 13:19:02;I;com.cloudhopper.smpp.impl.DefaultSmppSession;sync send PDU: (bind_transceiver: 0x0000002A 0x00000009 0x00000000 0x00000001) (body: systemId [smppclient1] password [password] systemType [] interfaceVersion [0x34] addressRange (0x00 0x00 [])) (opts: )
2013-06-12 13:19:02;I;com.cloudhopper.smpp.impl.DefaultSmppSession;received PDU: (bind_transceiver_resp: 0x00000018 0x80000009 0x00000000 0x00000001 result: "OK") (body: systemId [SMPPSim]) (opts: )
Try to send message
2013-06-12 13:19:02;I;com.cloudhopper.smpp.impl.DefaultSmppSession;sync send PDU: (submit_sm: 0x00000050 0x00000004 0x00000000 0x00000002) (body: (serviceType [] sourceAddr [0x05 0x00 [Test]] destAddr [0x01 0x01 [79111234567]] esmCls [0x00] regDlvry [0x00] dcs [0x08] message [041F04400438043204350442002004370435043C043B044F043D0438043D0021])) (opts: )
2013-06-12 13:19:02;I;com.cloudhopper.smpp.impl.DefaultSmppSession;received PDU: (submit_sm_resp: 0x00000012 0x80000004 0x00000000 0x00000002 result: "OK") (body: (messageId [4])) (opts: )
Message sent
Wait 10 seconds
Destroy session
2013-06-12 13:19:12;I;com.cloudhopper.smpp.impl.DefaultSmppSession;Successfully closed
2013-06-12 13:19:12;D;com.cloudhopper.smpp.impl.DefaultSmppSession;Unbind/close was requested, ignoring channelClosed event
Destroy client
Bye!
...
```

Из вывода видно, что cloudhopper логирует отправки пакетов, а так же hex dump содержимого пакетов.

Код приложения лежит в ветке pres_0_9_2 по адресу https://github.com/wizardjedi/my-spring-learning/tree/pres_0_9_2 .

# Обработка поступающих пакетов

Для обработки поступающих пакетов необходимо реализовать специализированный класс, который реализует интерфейс `SmppSessionHandler`.

Для начала переведём всё логирование на slf4jи отключим внутреннее логирование cloudhoper.

Отключим логирование пакетов и логирование hex-дампов пакетов.

```java
LoggingOptions loggingOptions = new LoggingOptions();

loggingOptions.setLogPdu(false);
loggingOptions.setLogBytes(false);

sessionConfig.setLoggingOptions(loggingOptions);
```

Реализуем отображение пришедших пакетов DELIVER_SM. Для этого реализуем собственный обработчик сессии.

App.java
```java
...
SmppSession session = client.bind(sessionConfig, new MySmppSessionHandler());
...
```

создадим класс обработчика сессии.

```java
public class MySmppSessionHandler extends DefaultSmppSessionHandler {
	public static Logger log = LoggerFactory.getLogger(MySmppSessionHandler.class);

	@Override
	public PduResponse firePduRequestReceived(PduRequest pduRequest) {
		if (
			pduRequest.isRequest()
			&& pduRequest.getClass() == DeliverSm.class
		) {
			log.debug("Got DELIVER_SM");

			DeliverSm dlr = (DeliverSm)pduRequest;

			log.debug("Msg id={}", dlr.getOptionalParameter(SmppConstants.TAG_RECEIPTED_MSG_ID));
			log.debug("Status={}", dlr.getOptionalParameter(SmppConstants.TAG_MSG_STATE));

			return pduRequest.createResponse();
		}

		return super.firePduRequestReceived(pduRequest);
	}
}
```

Данный обработчик расширяет стандартный обработчик и переопределяет метод, который вызывается в случае, если  поступил пакет.

Обработчик проверяет тип пакета и, если это DELIVIR_SM, то логирует TLV с ID сообщения и статусом.

Но отчёты о доставки будут отправляться только в том случае, если отчёт о доставке был запрошен. Поэтому добавим в метод `createSubmitSm` запрос на получение отчёта о доставке.

```java
//We would like to get delivery receipt
sm.setRegisteredDelivery((byte)1);
```

После этого можно собрать приложение и посмотреть на вывод.
```
$ mvn clean compile exec:java -Dexec.mainClass=com.a1systems.App
...
2013-06-12 14:47:27;W;com.cloudhopper.smpp.impl.DefaultSmppClient;Session configuration did not have a name set - skipping threadRenamer in pipeline
2013-06-12 14:47:27;D;com.a1systems.App;Try to send message
2013-06-12 14:47:27;D;com.a1systems.App;Message sent
2013-06-12 14:47:27;D;com.a1systems.App;Wait 10 seconds
2013-06-12 14:47:32;D;com.a1systems.MySmppSessionHandler;Got DELIVER_SM
2013-06-12 14:47:32;D;com.a1systems.MySmppSessionHandler;Msg id=receipted_message_id: 0x001E 0x0003 [313400]
2013-06-12 14:47:32;D;com.a1systems.MySmppSessionHandler;Status=message_state: 0x0427 0x0001 [02]
2013-06-12 14:47:37;D;com.a1systems.App;Destroy session
2013-06-12 14:47:37;I;com.cloudhopper.smpp.impl.DefaultSmppSession;Successfully closed
2013-06-12 14:47:37;D;com.cloudhopper.smpp.impl.DefaultSmppSession;Unbind/close was requested, ignoring channelClosed event
2013-06-12 14:47:37;D;com.a1systems.App;Destroy client
2013-06-12 14:47:37;D;com.a1systems.App;Bye!
```

Логирование пакетов не производится, но при получении DELIVER_SM после отправки срабатывает наш обработчик, который отвечает успешным DELIVER_SM_RESP'ом и логирует отчёт о доставке.

Изменённое приложение доступно по адресу https://github.com/wizardjedi/my-spring-learning/tree/pres_0_9_3 ветка pres_0_9_3.

# Отправка сообщений в асинхронном режиме

Рассмотренный способ отправки сообщений в прошлом разделе является блокирующим, то есть пока не будет получен ответ от SMSc или пока не будет достигнут предел по времени ожидания (таймаут) вызывающий поток будет заблокирован. Существует возможность отправлять сообщения не блокируя выызвающий поток. Для этого используется метод `sendRequestPdu()`, который принимает пакет на отправку, таймаут и признак синхронности отправки, а возвращает объект типа `WindowFuture`. Остановимся на каждом параметре подробнее:
 * пакет на отправку - пакет, который предполагается отправить
 * таймаут - максимальное время ожидание ответа на запроса
 * признак синхронности - `true`, если поток желает получить ответ на запрос и обработать его, `false` - если предполагается обработка в `SmppSessionHandler::fireExpectedPduResponseReceived`

Исходя из архитектуры приложения можно выбрать любой из типов отправки.

Рассмотрим на примере. Модифицируем наш предыдущим пример так, чтобы проиллюстрировать все 3 способа отправки сообщений.

```java
SubmitSm sm = createSubmitSm("Test", "79111234567", "Привет землянин!", "UCS-2");

log.debug("Try to send message 1");

SubmitSmResp ssmr = session.submit(sm, TimeUnit.SECONDS.toMillis(60));

log.debug("Got response 1 {}", ssmr);

log.debug("Try to send message 2");

WindowFuture<Integer, PduRequest, PduResponse> future = session.sendRequestPdu(sm, TimeUnit.SECONDS.toMillis(60), true);

while (!future.isDone()) {
	log.debug("Not done Succes is {}", future.isSuccess());
}

log.debug("Got response 2 {}", future.getResponse());

log.debug("Done Succes status is {}", future.isSuccess());
log.debug("Response time is {}", future.getAcceptToDoneTime());

log.debug("Try to send message 3");

WindowFuture<Integer, PduRequest, PduResponse> future2 = session.sendRequestPdu(sm, TimeUnit.SECONDS.toMillis(60), false);

while (!future2.isDone()) {
	log.debug("Not done Succes is {}", future2.isSuccess());
}

log.debug("Got response 3 {}", future2.getResponse());

log.debug("Done Succes status is {}", future2.isSuccess());
log.debug("Response time is {}", future2.getAcceptToDoneTime());

log.debug("Wait 10 seconds");
```

Добавим обработку поступления ответа на запрос в `SessionHandler`.

```java
@Override
public void fireExpectedPduResponseReceived(PduAsyncResponse pduAsyncResponse) {
	if (pduAsyncResponse.getResponse().getClass() == SubmitSmResp.class) {
		SubmitSmResp ssmr = (SubmitSmResp)pduAsyncResponse.getResponse();

		log.debug("Got response with MSG ID={} for seqnum={}", ssmr.getMessageId(), ssmr.getSequenceNumber());
	}
}
```

Запустим приложение и посмотрим на вывод:
```
$ mvn clean compile exec:java -Dexec.mainClass=com.a1systems.App
...
2013-06-14 17:36:16;W;com.a1systems.App.main();com.cloudhopper.smpp.impl.DefaultSmppClient;Session configuration did not have a name set - skipping threadRenamer in pipeline
2013-06-14 17:36:16;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Got DELIVER_SM
2013-06-14 17:36:16;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Msg id=null
2013-06-14 17:36:16;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Status=null
2013-06-14 17:36:16;D;com.a1systems.App.main();com.a1systems.App;Try to send message 1
2013-06-14 17:36:21;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Got DELIVER_SM
2013-06-14 17:36:21;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Msg id=null
2013-06-14 17:36:21;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Status=null
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Got response 1 (submit_sm_resp: 0x00000013 0x80000004 0x00000000 0x00000002 result: "OK") (body: (messageId [20])) (opts: )
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Try to send message 2
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Not done Succes is false
2013-06-14 17:36:26;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Got DELIVER_SM
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Not done Succes is false
2013-06-14 17:36:26;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Msg id=null
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Not done Succes is false
2013-06-14 17:36:26;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Status=null
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Not done Succes is false
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Not done Succes is false
...
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Not done Succes is false
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Got response 2 (submit_sm_resp: 0x00000013 0x80000004 0x00000000 0x00000002 result: "OK") (body: (messageId [21])) (opts: )
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Done Succes status is true
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Response time is 9
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Try to send message 3
...
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Not done Succes is false
2013-06-14 17:36:26;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Got DELIVER_SM
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Not done Succes is false
2013-06-14 17:36:26;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Msg id=null
2013-06-14 17:36:26;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Status=null
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Not done Succes is false
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Not done Succes is false
...
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Not done Succes is false
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Not done Succes is false
2013-06-14 17:36:26;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Got response with MSG ID=22 for seqnum=2
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Got response 3 (submit_sm_resp: 0x00000013 0x80000004 0x00000000 0x00000002 result: "OK") (body: (messageId [22])) (opts: )
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Done Succes status is true
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Response time is 11
2013-06-14 17:36:26;D;com.a1systems.App.main();com.a1systems.App;Wait 10 seconds
2013-06-14 17:36:27;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Got DELIVER_SM
2013-06-14 17:36:27;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Msg id=null
2013-06-14 17:36:27;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Status=null
2013-06-14 17:36:36;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Got DELIVER_SM
2013-06-14 17:36:36;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Msg id=null
2013-06-14 17:36:36;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Status=null
2013-06-14 17:36:36;D;com.a1systems.App.main();com.a1systems.App;Destroy session
2013-06-14 17:36:36;I;com.a1systems.App.main();com.cloudhopper.smpp.impl.DefaultSmppSession;Successfully closed
2013-06-14 17:36:36;D;New I/O  worker #1;com.cloudhopper.smpp.impl.DefaultSmppSession;Unbind/close was requested, ignoring channelClosed event
2013-06-14 17:36:36;D;com.a1systems.App.main();com.a1systems.App;Destroy client
2013-06-14 17:36:36;D;com.a1systems.App.main();com.a1systems.App;Bye! 
```

Часть строк вида `Not done Succes is false` опущена в выводе, но данный вывод хорошо иллюстрирует, что поток был заблокирован только при первом вызове, а для второго и третьего вызова обработка потока продолжалась. Кроме того, видно, что `SessionHandler` работает в потоке `New I/O  worker #1` и в случае с отправкой №3 ответ от SMSc был обработан `SessionHandler`ом в потоке `New I/O  worker #1`.

Репозиторий проекта расположен в ветке pres_0_9_4 по адресу https://github.com/wizardjedi/my-spring-learning/tree/pres_0_9_4.

# Задание объектов ссылки для пакетов

Мы научились создавать объекты запроса и отправлять их асинхронно, но как, например, отличить один пакет от другого.
Для этого в классе `Pdu` предусмотрено поле типа `Object`, которое повзоляет указывать или читать объект ссылки с помощью методов `setReferenceObject()` и `getReferenceObject()`.

Рассмотрим как можно переписать методы, чтобы указывать объект связи.

Добавим метод помощник для логирования.
```java
private static void log(WindowFuture<Integer, PduRequest, PduResponse> future) {
	SubmitSm req = (SubmitSm)future.getRequest();
	SubmitSmResp resp = (SubmitSmResp)future.getResponse();

	log.debug("Got response with MSG ID={} for APPID={}", resp.getMessageId(), req.getReferenceObject());
}
```

и внесём изменения в код отправки:
```java
SubmitSm sm1 = createSubmitSm("Test", "79111234567", "Привет землянин!", "UCS-2");

log.debug("Try to send message");

sm1.setReferenceObject("Hello1");

WindowFuture<Integer, PduRequest, PduResponse> future = session.sendRequestPdu(sm1, TimeUnit.SECONDS.toMillis(60), false);

SubmitSm sm2 = createSubmitSm("Test", "79111234567", "Привет землянин!", "UCS-2");

sm2.setReferenceObject("Hello2");

WindowFuture<Integer, PduRequest, PduResponse> future2 = session.sendRequestPdu(sm2, TimeUnit.SECONDS.toMillis(60), false);

while (
	!future2.isDone()
	|| !future.isDone()
) {
	log.debug("Not done");
}

log(future);
log(future2);
```

и также изменения в `SessionHandler`.

```java
@Override
public void fireExpectedPduResponseReceived(PduAsyncResponse pduAsyncResponse) {
	if (pduAsyncResponse.getResponse().getClass() == SubmitSmResp.class) {
		SubmitSm req = (SubmitSm)pduAsyncResponse.getRequest();
		log.debug("Got response for APPID={}", req.getReferenceObject());

		SubmitSmResp ssmr = (SubmitSmResp)pduAsyncResponse.getResponse();

		log.debug("Got response with MSG ID={} for seqnum={}", ssmr.getMessageId(), ssmr.getSequenceNumber());
	}
}
```

Запустим приложение и посмотрим на вывод:
```
$ mvn clean compile exec:java -Dexec.mainClass=com.a1systems.App
...
2013-06-14 18:07:33;D;com.a1systems.App.main();com.a1systems.App;Try to send message
2013-06-14 18:07:43;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Got response for APPID=Hello1
2013-06-14 18:07:43;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Got response with MSG ID=32 for seqnum=2
...
2013-06-14 18:07:43;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Got response for APPID=Hello2
2013-06-14 18:07:43;D;New I/O  worker #1;com.a1systems.MySmppSessionHandler;Got response with MSG ID=33 for seqnum=3
...
2013-06-14 18:07:43;D;com.a1systems.App.main();com.a1systems.App;Got response with MSG ID=32 for APPID=Hello1
2013-06-14 18:07:43;D;com.a1systems.App.main();com.a1systems.App;Got response with MSG ID=33 for APPID=Hello2
```

Как видно из вывода можно обращаться к объекту связи из любого места и получать соответствующий объект. В нашем случае объектом связи была строка, но в общем случае это может быть любой объект.

Пример приложения доступен в ветке pres_0_9_5 по адресу https://github.com/wizardjedi/my-spring-learning/tree/pres_0_9_5.

# Создание класса клиента

Мы добавили функциональность по поддержке подключения к SMSc, настройки подключения, настройки логирования и  собственный обработчик для сессии, научились отправлять сообщения синхронно и асинхронно, а также отличать пакеты ответов между собой.

Теперь пришло время создать класс, который будет скрывать детали реализации и реализует ещё повторное соединение в случае разрыва связи или невозможности подключения, а также посылку пакетов `ENQUIRE_LINK` для поддержки сессии поднятой. За ребинд и посылку пакета `enquire_link` будут отвечать соответствующие классы наследованные от `TimerTask`, а периодический запуск будет реализован через объект таймера `Timer`. 