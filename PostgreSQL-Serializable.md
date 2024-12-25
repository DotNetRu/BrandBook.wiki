# Антон Черняев «Дружим .NET и PostgreSQL Serializable с параллельностью»

Для создания надёжной Backend-системы нам важно иметь консистентные данные в базе данных и быть уверенными, что при очередной обработке операции они 100% актуальные. В докладе поговорим как параллельные операции в системе могут нарушать наши желания, а также какие есть способы решать такую задачу. Посмотрим как с этим может помочь уровень изолированности транзакций Serializable в PostgreSQL, а также какие подводные камни он содержит и к чему стоит быть готовым, выбирая такое решение.

---

Доклад представил [[Антон Черняев|Anton-Chernyaev]] в рамках [[Встречи SpbDotNet №104|SpbDotNet-104]].

## Слайды

[![Слайды](https://opengraph.githubassets.com/c33ecedfe5eb9ae605596df37c2a7ed2cb1902c94a0917cb73816ecf40f31271/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/PostgreSQL-Serializable.pdf)

## Видео

https://www.youtube.com/watch?v=mtsEUN_MORY

