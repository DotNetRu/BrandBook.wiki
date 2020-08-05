# Артём Микулич «Как интегрироваться с (не-)надёжным third-party API при помощи Polly»

Интеграция с third-party сервисами дело неблагодарное. Когда мы делаем запросы в сторонний сервис, всегда есть вероятность, что что-то может пойти «не так» — отвалится сеть, сервис выбросит 429 Too Many Requests и т.д. 

Зачастую мы не можем устранить причину таких проблем, но в наших силах минимизировать возникающий ущерб. Вы наверняка слышали о Retry-логике, кешировании, fallback-механизмах. До появления библиотеки Polly всё это мы изобретали сами. Но теперь у нас есть отличный инструмент, который сохранит наше время и нервы.

---

Доклад представил [[Артём Микулич|Artem-Mikulich]] в рамках [[Встречи SpbDotNet №60|SpbDotNet-60]].

## Демо

[![Демо](https://avatars2.githubusercontent.com/u/6126218?s=400&v=4)](https://github.com/amikulich/polly-best-practices)

## Слайды

[![Слайды](https://files.speakerdeck.com/presentations/5dd8240869a4414d941562e235cfc488/slide_0.jpg?654265)](https://speakerdeck.com/dotnetru/artiom-mikulich-kak-intieghrirovat-sia-s-nie-nadiozhnym-third-party-api-pri-pomoshchi-polly)

## Видео

[![Видео](https://i.ytimg.com/vi/PAic9JHl6LA/sddefault.jpg)](https://www.youtube.com/watch?v=PAic9JHl6LA)

