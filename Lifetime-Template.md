# Станислав Сидристый «Шаблон Lifetime: для сложного Disposing»

Стандартный шаблон IDisposable решает множество задач освобождения ресурсов, перед которыми стоит разработчик. Однако для многих ситуаций приходится сначала поломать мозги, а потом – пальцы, чтобы решить те или иные проблемы в очерёдности вызова Dispose. Мы поговорим о простом, но крайне эффективном шаблоне, который по сути выполняет IoC процесса Dispose: Lifetime.

---

Доклад представил [[Станислав Сидристый|Stanislav-Sidristy]] в рамках [[Встречи SpbDotNet №25|SpbDotNet-25]].

## Демо

[![Демо](https://avatars3.githubusercontent.com/u/1454688?s=400&v=4)](https://github.com/sidristij/dataflow)

## Слайды

[![Слайды](https://opengraph.githubassets.com/b9f73cc753188037de7b49fceadf12a1573e95ce7ac1b7f78e002c24a1142c5c/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/Lifetime-Template.pdf)

## Видео

[![Видео](https://i.ytimg.com/vi/F5oOYKTFpcQ/sddefault.jpg)](https://www.youtube.com/watch?v=F5oOYKTFpcQ)

