# Снятие HEAP дампа с работающего приложения (используя JMAP)

Получение HEAP-дампа можно произвести как удалённо, используя VisualVM, либо через командную строку, зная PID приложения.

```
jmap -dump:format=b,file=dump.bin <javaProcessIdHere>
```

После получения дампа данный файл можно проанализировать либо в VisualVM, либо в Eclips Memory Analyzer Tool ( https://www.eclipse.org/mat/ ). Хотя бывает достаточно посмотреть содержимое дампа с помощью less, чтобы понять какие именно объекты занимают память.

Если дамп не удалось снять, то можно добавить опцию -F - force для снятия дампа.

> Во время снятия дампа приложение будет остановлено. Процесс снятия дампа может быть длительным. Например, дампы размером в 1GB снимаются десятки минут.

# Снятие HEAP дампа с работающего приложения (используя GDB+JMAP)

> На машине должен быть установлен GDB ( sudo apt-get install gdb )

Источник рецепта находится тут: [gdb+jmap heap dump](http://blogs.atlassian.com/2013/03/so-you-want-your-jvms-heap/).

Кратко рецепт можно описать так:
```
$ sudo gdb --pid=16837
...
(gdb) gcore /tmp/jvm.core
Saved corefile /tmp/jvm.core
(gdb) detach
(gdb) quit
$ sudo jmap -dump:format=b,file=jvm.hprof /usr/bin/java /tmp/jvm.core
# Which will output...
Attaching to core /tmp/jvm.core from executable /usr/bin/java, please wait...
Debugger attached successfully.
Server compiler detected.
JVM version is 23.5-b02
Dumping heap to jvm.hprof ...
...
Heap dump file created
```

Для удобства авторы рецепта приготовили shell-скрипт (скрипт есть статье или https://gist.github.com/wizardjedi/c1ab6a45615e443278e8) для автоматизации снятия дампов.

```
$ wget https://gist.githubusercontent.com/wizardjedi/c1ab6a45615e443278e8/raw/gdb-head-dump.sh
$ chmod +x gdb-head-dump.sh
$ ./gdb-head-dump.sh 57464
```

> Приложение тоже "замораживается" на время снятие core-dump'а, но это время гораздо более короткое, чем с случае jmap. Core-dump в 1Gb делается менее секунды. Снятие heap dump'а занимает также много времени, но в данном случае приложение может работать.
> Так как снятие heap dump'а производится по core dump'у, то этот процесс можно проводить на другой машине.

# Анализ heap dump'а с помощью jhat

В состав JVM входит утилита jhat, которая позволяет проводить анализ heap dump'а.

```
$ jhat dump.hprof 
Reading from dump.hprof...
Dump file created Sun May 04 00:30:12 MSK 2014
Snapshot read, resolving...
Resolving 0 objects...
WARNING:  hprof file does not include java.lang.Class!
WARNING:  hprof file does not include java.lang.String!
WARNING:  hprof file does not include java.lang.ClassLoader!
Chasing references, expect 0 dots
Eliminating duplicate references
Snapshot resolved.
Started HTTP server on port 7000
Server is ready.
```

На порту 7000 запускается web-интерфейс, с помощью которого можно проводить простой анализ heap dump'а.