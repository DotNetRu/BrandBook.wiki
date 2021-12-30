# Станислав Сидристый «ThreadPool для сервиса, адаптирующегося под внешнюю нагрузку»

Встроенный ThreadPool хорош во всём. Будучи реализованным через алгоритм hill climbing, он умеет грамотно утилизировать ресурсы. Однако история с сервисами, работающими через протокол SMB, продолжается. Как итог — хочется иметь такое решение по скачиванию файлов с удалённого сервера, которое бы с одной стороны максимально утилизировало CPU и сеть, а с другой — не мешало бы остальной системе, гибко сокращая утилизируемые ресурсы при возрастании нагрузки на более высокоприоритетных сервисах.

---

Доклад представил [[Станислав Сидристый|Stanislav-Sidristy]] в рамках [[Встречи SpbDotNet №77|SpbDotNet-77]].

## Демо

[![Демо](https://opengraph.githubassets.com/4986e03188cac8aa4b9ac1bb96495c351082f931feefec672b170295d85d0b21/sidristij/threading-kit)](https://github.com/sidristij/threading-kit)

## Слайды

[![Слайды](https://opengraph.githubassets.com/b9f73cc753188037de7b49fceadf12a1573e95ce7ac1b7f78e002c24a1142c5c/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/ThreadPool-Adapts-to-External-Load.pdf)

## Видео

https://www.youtube.com/watch?v=LbiuLwNJd1I

