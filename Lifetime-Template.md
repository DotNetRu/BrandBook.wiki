# Станислав Сидристый «Шаблон Lifetime: для сложного Disposing»

Стандартный шаблон IDisposable решает множество задач освобождения ресурсов, перед которыми стоит разработчик. Однако для многих ситуаций приходится сначала поломать мозги, а потом – пальцы, чтобы решить те или иные проблемы в очерёдности вызова Dispose. Мы поговорим о простом, но крайне эффективном шаблоне, который по сути выполняет IoC процесса Dispose: Lifetime.

---

Доклад представил [Станислав Сидристый](Stanislav-Sidristy) в рамках [Встречи SpbDotNet №25](SpbDotNet-25).

## Демо

https://github.com/sidristij/dataflow

## Слайды

[![Слайды](https://opengraph.githubassets.com/473b3e07250f36a8eef4d93c9fff009fa5a5c07866bce20b828b025f3dd63c00/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/Lifetime-Template.pdf)

## Видео

[![Видео](https://i.ytimg.com/vi/F5oOYKTFpcQ/sddefault.jpg)](https://www.youtube.com/watch?v=F5oOYKTFpcQ)

