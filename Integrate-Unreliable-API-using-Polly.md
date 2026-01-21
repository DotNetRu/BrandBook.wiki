# Артём Микулич «Как интегрироваться с (не-)надёжным third-party API при помощи Polly»

Интеграция с third-party сервисами дело неблагодарное. Когда мы делаем запросы в сторонний сервис, всегда есть вероятность, что что-то может пойти «не так» — отвалится сеть, сервис выбросит 429 Too Many Requests и т.д. 

Зачастую мы не можем устранить причину таких проблем, но в наших силах минимизировать возникающий ущерб. Вы наверняка слышали о Retry-логике, кешировании, fallback-механизмах. До появления библиотеки Polly всё это мы изобретали сами. Но теперь у нас есть отличный инструмент, который сохранит наше время и нервы.

---

Доклад представил [Артём Микулич](Artem-Mikulich) в рамках [Встречи SpbDotNet №60](SpbDotNet-60).

## Демо

[![Демо](https://opengraph.githubassets.com/ecaddaa8dd4a4578923a6808cfb840863a681f9f592c5204769a1ce75c0057e8/amikulich/polly-best-practices)](https://github.com/amikulich/polly-best-practices)

## Слайды

[![Слайды](https://opengraph.githubassets.com/473b3e07250f36a8eef4d93c9fff009fa5a5c07866bce20b828b025f3dd63c00/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/Integrate-Unreliable-API-using-Polly.pdf)

## Видео

[![Видео](https://i.ytimg.com/vi/PAic9JHl6LA/sddefault.jpg)](https://www.youtube.com/watch?v=PAic9JHl6LA)

