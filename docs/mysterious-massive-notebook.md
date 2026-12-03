---
title: облако яндекс
titleTemplate: Skald - %s
description: Порядок создания статического хостинга в облаке яндекс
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

# Облако яндекс

## Порядок создания статического хостинга в облаке яндекс

1. **Хостинг**\
   Создайте хостинг статических сайтов по инструкции.\
   https://yandex.cloud/ru/docs/storage/operations/hosting/own-domain

2. **CORS**\
   Сконфигурируйте CORS. Установите "Allowed Origins" в "\*", "Allowed Methods" в "GET, PUT, HEAD, DELETE" и "Allowed Headers" в "\*, Authorization".\
   https://yandex.cloud/ru/docs/storage/operations/buckets/cors

3. **Аккаунт**\
   Создайте сервисный аккаунт.\
   https://yandex.cloud/ru/docs/iam/operations/sa/create

4. **ACL**\
   Выдайте созданному в предыдущем шаге сервисному аккаунту разрешения "READ & WRITE" для бакета, в котором хранятся файлы статического хостинга.\
   https://yandex.cloud/ru/docs/storage/operations/buckets/edit-acl

5. **Ключи**\
   Создайте статические ключи доступа и сохраните их. Они пригодятся для входа через Skald.\
   https://yandex.cloud/ru/docs/iam/operations/sa/create-access-key

***

**После выполнения всех шагов эти параметры пригодятся для подключения Skald к хранилищу**

| Название              | Значение                               |
| :-------------------- | :------------------------------------- |
| **bucket**            | название бакета, совпадающее с доменом |
| **access key id**     | id статического ключа доступа          |
| **secret access key** | статический ключ доступа               |
| **endpoint url**      | https://storage.yandexcloud.net        |
| **region**            | ru-central1                            |

### Оплата

Оплата яндекс облака производится по инструкции https://yandex.cloud/ru/docs/billing/operations/pay-the-bill
