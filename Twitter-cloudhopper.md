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