# Евгений Пешков «ConcurrencyToolkit»

В .NET из коробки есть разные примитивы синхронизации и concurrent-коллекции: SemaphoreSiim, ConcurrentDictionary, ConcurrentQueue, BlockingCollection, Channel и другие. Реализация подобных примитивов – всегда tradeoff: между сложностью кода, блокировками, аллокациями.

Чтобы привнести в .NET мир новые достижения в concurrency из других платформ, Евгений Пешков разработал библиотеку ConcurrencyToolkit, с альтернативными реализациями async семафоров и key-value коллекций. Подробно поговорим о ней, а также о других библиотеках для написания производительного многопоточного кода, таких как Disruptor.NET и NonBlocking.

---

Доклад представил [Евгений Пешков](Evgeniy-Peshkov) в рамках [Встречи SpbDotNet №93](SpbDotNet-93).

## Демо

[![Демо](https://opengraph.githubassets.com/e67f69e5adc7bf309c16f8b029a4691c6a0eb7312aa747c7a40f2a9fc72ab89b/epeshk/ConcurrencyToolkit)](https://github.com/epeshk/ConcurrencyToolkit)

## Слайды

[![Слайды](https://opengraph.githubassets.com/473b3e07250f36a8eef4d93c9fff009fa5a5c07866bce20b828b025f3dd63c00/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/ConcurrencyToolkit.pdf)

## Видео

[![Видео](https://i.ytimg.com/vi/95eaqxTJqm4/sddefault.jpg)](https://www.youtube.com/watch?v=95eaqxTJqm4)

