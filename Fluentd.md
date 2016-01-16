![Fluentd logo](http://www.fluentd.org/assets/img/miscellany/fluentd-logo.png) Fluentd ( [http://www.fluentd.org/](http://www.fluentd.org/) ) - система для сбора и обработки данных, основная задача которой построение единого унифицированного слоя журналирования.

![Fluent schema](http://docs.fluentd.org/images/fluentd-architecture.png)

Fluentd написан на ruby и имеет множество плагинов для интеграции со сторонними сервисами.

Жизненный цикл сообщения в Fluentd можно разделить на 4 этапа.

* Получение данных
* Поиск соответствий
* Фильтрация
* Вывод данных

Структурно можно представить Fluentd так:
![Fluent structure](http://www.fluentd.org/assets/img/architecture/pluggable.png)