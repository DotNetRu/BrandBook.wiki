# Юрий Малич «ValueString – строка как value type»

В этом докладе Юрий расскажет о типе ValueString, который представляет строку как value type. Использование этого типа упрощает импорт и обработку сырых текстовых данных за счёт уменьшения проверок на null, расширения функциональности, уменьшения громоздкости и улучшения читабельности кода.

Поговорим о случаях, при которых можно получить NullReferenceException в коде программы, использующей библиотечный ссылочный тип String, несмотря на статический анализ компилятора при включённой NRT-аннотации, и как ValueString решает эти проблемы. Обсудим плюсы, минусы и опыт использования собственного нового типа.

---

Доклад представил [Юрий Малич](Yuri-Malich) в рамках [Встречи SpbDotNet №105](SpbDotNet-105).

## Слайды

[![Слайды](https://opengraph.githubassets.com/473b3e07250f36a8eef4d93c9fff009fa5a5c07866bce20b828b025f3dd63c00/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/String-as-Value-Type.pdf)

## Видео

[![Видео](https://i.ytimg.com/vi/Dz_ZRSTdN4I/sddefault.jpg)](https://www.youtube.com/watch?v=Dz_ZRSTdN4I)

