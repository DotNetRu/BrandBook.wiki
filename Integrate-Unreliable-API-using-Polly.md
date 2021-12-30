# Артём Микулич «Как интегрироваться с (не-)надёжным third-party API при помощи Polly»

Интеграция с third-party сервисами дело неблагодарное. Когда мы делаем запросы в сторонний сервис, всегда есть вероятность, что что-то может пойти «не так» — отвалится сеть, сервис выбросит 429 Too Many Requests и т.д. 

Зачастую мы не можем устранить причину таких проблем, но в наших силах минимизировать возникающий ущерб. Вы наверняка слышали о Retry-логике, кешировании, fallback-механизмах. До появления библиотеки Polly всё это мы изобретали сами. Но теперь у нас есть отличный инструмент, который сохранит наше время и нервы.

---

Доклад представил [[Артём Микулич|Artem-Mikulich]] в рамках [[Встречи SpbDotNet №60|SpbDotNet-60]].

## Демо

[![Демо](https://avatars2.githubusercontent.com/u/6126218?s=400&v=4)](https://github.com/amikulich/polly-best-practices)

## Слайды

[![Слайды](https://opengraph.githubassets.com/b9f73cc753188037de7b49fceadf12a1573e95ce7ac1b7f78e002c24a1142c5c/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/Integrate-Unreliable-API-using-Polly.pdf)

## Видео

[![Видео](https://i.ytimg.com/vi/PAic9JHl6LA/sddefault.jpg)](https://www.youtube.com/watch?v=PAic9JHl6LA)

