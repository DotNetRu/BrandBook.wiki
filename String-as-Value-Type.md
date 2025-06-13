# Юрий Малич «ValueString – строка как value type»

В этом докладе Юрий расскажет о типе ValueString, который представляет строку как value type. Использование этого типа упрощает импорт и обработку сырых текстовых данных за счёт уменьшения проверок на null, расширения функциональности, уменьшения громоздкости и улучшения читабельности кода.

Поговорим о случаях, при которых можно получить NullReferenceException в коде программы, использующей библиотечный ссылочный тип String, несмотря на статический анализ компилятора при включённой NRT-аннотации, и как ValueString решает эти проблемы. Обсудим плюсы, минусы и опыт использования собственного нового типа.

---

Доклад представил [[Юрий Малич|Yuri-Malich]] в рамках [[Встречи SpbDotNet №105|SpbDotNet-105]].

## Слайды

[![Слайды](https://opengraph.githubassets.com/66b579fc06185d78df6bc3de7236d2f4ecee7999f28eb34c0e0e64700a3468ea/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/String-as-Value-Type.pdf)

## Видео

https://www.youtube.com/watch?v=Dz_ZRSTdN4I

