# Домашнее задание к занятию "`Средство визуализации Grafana`" - `Белов Михаил`


---

### Задание 1

1. Используя директорию [help](https://github.com/netology-code/mnt-homeworks/blob/MNT-video/10-monitoring-03-grafana/help) внутри этого домашнего задания, запустите связку prometheus-grafana.
2. Зайдите в веб-интерфейс grafana, используя авторизационные данные, указанные в манифесте docker-compose.
3. Подключите поднятый вами prometheus, как источник данных.
4. Решение домашнего задания — скриншот веб-интерфейса grafana со списком подключенных Datasource.

![Grafana - Data Source](./img/grafana-data_source.png)
---

### Задание 2

Изучите самостоятельно ресурсы:

1. [PromQL tutorial for beginners and humans.](https://valyala.medium.com/promql-tutorial-for-beginners-9ab455142085)

2. [Understanding Machine CPU usage.](https://www.robustperception.io/understanding-machine-cpu-usage)

3. [Introduction to PromQL, the Prometheus query language.](https://grafana.com/blog/2020/02/04/introduction-to-promql-the-prometheus-query-language/)

Создайте Dashboard и в ней создайте Panels:

- утилизация CPU для nodeexporter (в процентах, 100-idle);
```
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```
- CPULA 1/5/15;

`3 запроса с использованием Legend`
```
node_load1
node_load5
node_load15
```
- количество свободной оперативной памяти;
```
node_memory_MemTotal_bytes
node_memory_MemFree_bytes
```
- количество места на файловой системе.
```
node_filesystem_avail_bytes{fstype!~"tmpfs|devtmpfs|squashfs|overlay"}
```

Для решения этого задания приведите promql-запросы для выдачи этих метрик, а также скриншот получившейся Dashboard.

![Dashboard](./img/dashboard.png)
---

### Задание 3

1. Создайте для каждой Dashboard подходящее правило alert — можно обратиться к первой лекции в блоке «Мониторинг».
2. В качестве решения задания приведите скриншот вашей итоговой Dashboard.

![Alerts](./img/alerts.png)

`В современных версиях Grafana алерты привязываются в настройке самого алерта, не отображаясь отдельной вкладкой в панели:`

![Alert at dashboard](./img/alert-dashboard.png)
---

 ### Задание 4

 1. Сохраните ваш Dashboard.Для этого перейдите в настройки Dashboard, выберите в боковом меню «JSON MODEL». Далее скопируйте отображаемое json-содержимое в отдельный файл и сохраните его.
2. В качестве решения задания приведите листинг [этого файла](JSON-model.txt).


