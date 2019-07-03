# Konrad Kokosa «Ref struct, ref readonly struct, ref returning, ref everything!»

Managed pointers, in the form of ref variables, existed in .NET since the very beginning. But only recently they gained much bigger interest - there are such constructs like in parameters, local ref variables and readonly refs. Moreover, recently so-called ref structs were introduced and in the context of Span<T> type one could hear of byref-like instance fields. We can hear about those "ref-something" things a lot, but should one really care?

I believe so, as all those changes perfectly fit into the ongoing process of speeding up .NET and its performance possibilities. There is a lot of ways to optimize your code with the conscious use of those constructs, although some caveats exist that we should be aware of. Let me introduce you to such "ref-world"!

---

Доклад представил [[Konrad Kokosa|Konrad-Kokosa]] в рамках [[Встречи SpbDotNet №45|SpbDotNet-45]].

## Слайды

[![Слайды](https://speakerd.s3.amazonaws.com/presentations/066164353af647e6b128b58edbef757d/slide_0.jpg?518491)](https://speakerdeck.com/dotnetru/konrad-kokosa-ref-struct-ref-readonly-struct-ref-returning-ref-everything)

## Видео

[![Видео](https://i.ytimg.com/vi/bYBbhqvC26Y/sddefault.jpg)](https://www.youtube.com/watch?v=bYBbhqvC26Y)

