# Антон Черняев «Дружим .NET и PostgreSQL Serializable с параллельностью»

Для создания надёжной Backend-системы нам важно иметь консистентные данные в базе данных и быть уверенными, что при очередной обработке операции они 100% актуальные. В докладе поговорим как параллельные операции в системе могут нарушать наши желания, а также какие есть способы решать такую задачу. Посмотрим как с этим может помочь уровень изолированности транзакций Serializable в PostgreSQL, а также какие подводные камни он содержит и к чему стоит быть готовым, выбирая такое решение.

---

Доклад представил [Антон Черняев](Anton-Chernyaev) в рамках [Встречи SpbDotNet №104](SpbDotNet-104).

## Слайды

[![Слайды](https://opengraph.githubassets.com/473b3e07250f36a8eef4d93c9fff009fa5a5c07866bce20b828b025f3dd63c00/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/PostgreSQL-Serializable.pdf)

## Видео

[![Видео](https://i.ytimg.com/vi/mtsEUN_MORY/sddefault.jpg)](https://www.youtube.com/watch?v=mtsEUN_MORY)

