# Евгений Пешков «ConcurrencyToolkit»

В .NET из коробки есть разные примитивы синхронизации и concurrent-коллекции: SemaphoreSiim, ConcurrentDictionary, ConcurrentQueue, BlockingCollection, Channel и другие. Реализация подобных примитивов – всегда tradeoff: между сложностью кода, блокировками, аллокациями.

Чтобы привнести в .NET мир новые достижения в concurrency из других платформ, Евгений Пешков разработал библиотеку ConcurrencyToolkit, с альтернативными реализациями async семафоров и key-value коллекций. Подробно поговорим о ней, а также о других библиотеках для написания производительного многопоточного кода, таких как Disruptor.NET и NonBlocking.

---

Доклад представил [[Евгений Пешков|Evgeniy-Peshkov]] в рамках [[Встречи SpbDotNet №93|SpbDotNet-93]].

## Демо

[![Демо](https://opengraph.githubassets.com/cd9669ee62601018dc90757db381e7f8326c4626f26e491169162130bc304988/epeshk/ConcurrencyToolkit)](https://github.com/epeshk/ConcurrencyToolkit)

## Слайды

[![Слайды](https://opengraph.githubassets.com/a023cd78c6adf5edfdbd8e8c097fa267b78ef3a9ba6e1f9510617ae7dc28365a/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/ConcurrencyToolkit.pdf)

## Видео

https://www.youtube.com/watch?v=95eaqxTJqm4

