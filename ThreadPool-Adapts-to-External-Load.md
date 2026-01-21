# Станислав Сидристый «ThreadPool для сервиса, адаптирующегося под внешнюю нагрузку»

Встроенный ThreadPool хорош во всём. Будучи реализованным через алгоритм hill climbing, он умеет грамотно утилизировать ресурсы. Однако история с сервисами, работающими через протокол SMB, продолжается. Как итог — хочется иметь такое решение по скачиванию файлов с удалённого сервера, которое бы с одной стороны максимально утилизировало CPU и сеть, а с другой — не мешало бы остальной системе, гибко сокращая утилизируемые ресурсы при возрастании нагрузки на более высокоприоритетных сервисах.

---

Доклад представил [Станислав Сидристый](Stanislav-Sidristy) в рамках [Встречи SpbDotNet №77](SpbDotNet-77).

## Демо

[![Демо](https://opengraph.githubassets.com/d77d3c5bced40cb3ae1134150a93a28b532215657aacd5be15886bc6eb2f5aab/sidristij/threading-kit)](https://github.com/sidristij/threading-kit)

## Слайды

[![Слайды](https://opengraph.githubassets.com/473b3e07250f36a8eef4d93c9fff009fa5a5c07866bce20b828b025f3dd63c00/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/ThreadPool-Adapts-to-External-Load.pdf)

## Видео

[![Видео](https://i.ytimg.com/vi/LbiuLwNJd1I/sddefault.jpg)](https://www.youtube.com/watch?v=LbiuLwNJd1I)

