# Дмитрий Нестерук «Брокеры событий как связующий элемент архитектуры»

Что будет если мы совместим паттерны Command, Observer и Mediator? У нас получится сущность именуемая "брокер событий" (также известна как "шина событий" — event bus). Эта конструкция представляет собой центральный шлюз, через который все компоненты системы общаются друг с другом. В этом докладе мы посмотрим на типовые реализации брокера событий и обсудим как такие брокеры применяются в контекте таких подходов как CQRS и Event Sourcing.

---

Доклад представил [[Дмитрий Нестерук|Dmitri-Nesteruk]] в рамках [[Встречи SpbDotNet №49|SpbDotNet-49]].

## Слайды

[![Слайды](https://opengraph.githubassets.com/b9f73cc753188037de7b49fceadf12a1573e95ce7ac1b7f78e002c24a1142c5c/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/Event-Brokers-as-Connecting-Element-of-Architecture.pdf)

## Видео

[![Видео](https://i.ytimg.com/vi/1m6DxBqirc8/sddefault.jpg)](https://www.youtube.com/watch?v=1m6DxBqirc8)

