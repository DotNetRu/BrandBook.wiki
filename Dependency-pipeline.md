# Андрей Сергеев «Dependency pipeline»

В современной промышленной разработке широко используется инверсия управления и внедрение зависимостей — как подход и как набор популярных Dependency Injection-фреймворков, которые, с помощью в том числе механизма рефлексии, обходят ограничения модели ОО-языков.

В докладе мы расскажем, как мы прошли этот путь: задавались вопросами, нашли ответы и создали решение в функциональном стиле — Dependency Pipeline — готовое для стандартного DI-механизма .NET Core (а также которое может быть адаптировано для сторонних DI-решений, если они используются в .NET Core напрямую).

Также расскажем о том, как теперь, после внедрения Dependency Pipeline, мы регистрируем web-контроллеры с помощью наиболее общего механизма .NET Core, нежели предлагаемое по умолчанию более частное решение в типовом .NET Core-сервисе.

---

Доклад представил [[Андрей Сергеев|Andrey-Sergeev]] в рамках [[Встречи MskDotNet №49|MskDotNet-49]].

## Слайды

[![Слайды](https://opengraph.githubassets.com/d527f27479a0640daaeb7b74c2e6e957d892882ceb12cee3dfc751dc57e5f872/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/Dependency-pipeline.pdf)

## Видео

[![Видео](https://i.ytimg.com/vi/pI_FCRAoUQs/sddefault.jpg?sqp=-oaymwEmCOADEOgC8quKqQMa8AEB-AH-CYAC0AWKAgwIABABGGUgZShlMA8=&rs=AOn4CLBYq8dpC3pSrqttU5KAQ6d8XgBFTg)](https://youtu.be/pI_FCRAoUQs)

