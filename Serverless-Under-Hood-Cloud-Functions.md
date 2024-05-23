# Максим Шошин «Serverless. Под капотом Cloud Functions»

Доклад о внутреннем устройстве Cloud Functions в Yandex Cloud. Подобный сервис реализован у всех крупных облачных провайдеров — Azure, AWS и Google Cloud. 

Доклад для тех, кто планирует использовать в своей работе serverless-сервисы и хочет глубже понимать, как устроены механизмы работы одного из самых базовых сервисов этой экосистемы. 

Этот доклад также будет любопытен тем, кто интересуется внутренним устройством высоконагруженного распределённого сервиса. 

Рассмотрим:
- Примеры использования и границы применимости сервиса Cloud Functions.
- Распределённую архитектуру и внутреннее устройство системы.
- Планировщик, механизм масштабирования и эвристики.
- Проблемы, с которыми сталкивались, и пути их решения.

---

Доклад представил [[Максим Шошин|Maxim-Shoshin]] в рамках [[Встречи SpbDotNet №92|SpbDotNet-92]].

## Слайды

[![Слайды](https://opengraph.githubassets.com/a023cd78c6adf5edfdbd8e8c097fa267b78ef3a9ba6e1f9510617ae7dc28365a/DotNetRu/AuditBlobs)](https://github.com/DotNetRu/AuditBlobs/blob/master/slides/Serverless-Under-Hood-Cloud-Functions.pdf)

## Видео

https://www.youtube.com/watch?v=oCVjSOjnMAY

