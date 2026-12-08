---
title: облако таймвеб
titleTemplate: Skald - %s
description: Порядок создания статического хостинга в облаке таймвеб
keywords:
  -
attrs:
  un-cloak: true
  class:
    - container
    - mx-auto
    - prose
    - prose-sm
    - sm:prose-base
    - dark:prose-invert
hidden: false
template: false
icon: twemoji:page-facing-up
---

# Облако таймвеб

## Порядок создания статического хостинга в облаке таймвеб

1. **Хостинг**\
   Создайте хостинг статических сайтов по инструкции.\
   https://timeweb.cloud/docs/s3-storage/supported-features/static-websites

2. **CORS**\
   Сконфигурируйте CORS. Установите "Allowed Origins" в "\*", "Allowed Methods" в "GET, PUT, HEAD, DELETE" и "Allowed Headers" в "\*, Authorization".\
   https://timeweb.cloud/docs/s3-storage/supported-features/cors-setup

3. **Ключи**\
   Скопируйте реквизиты для подключения. Они пригодятся для входа через Skald.\
   https://timeweb.cloud/docs/s3-storage/manage-storage/manage-buckets#podkluchenie-k-baketu-i-rabota-s-fajlami

***

**После выполнения всех шагов эти параметры пригодятся для подключения Skald к хранилищу**

| Название              | Значение                               |
| :-------------------- | :------------------------------------- |
| **bucket**            | название бакета, совпадающее с доменом |
| **access key id**     | id статического ключа доступа          |
| **secret access key** | статический ключ доступа               |
| **endpoint url**      | https://s3.twcstorage.ru.              |
| **region**            | ru-1                                   |

### Оплата

Оплата облака таймвеб производится по инструкции https://timeweb.cloud/docs/service-payments/balance-top-up
