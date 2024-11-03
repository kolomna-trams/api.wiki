## Тарифы

> **Если вы хотите единожды узнать тарифы, вы можете это сделать [на сайте](https://kolomna-trams.ru/travel/#pay) или [в репозитории открытых данных](https://github.com/kolomna-trams/open-data/tree/main/fares)**

Получить тарифы (стоимость и способы оплаты) проезда на трамвае.

```
GET https://kolomna-trams.ru/api/get_fares?key={key}&date={date}&type={type}&passenger_type={passenger_type}
```

### Параметры запроса

- [key] — ваш API-ключ
- [date] — дата. Если параметр опущен, будут показаны актуальные тарифы
- [type] — тип (способ оплаты). Если параметр опущен, возвращаются все типы тарифов
- [passenger_type] — тип пассажира. Если параметр опущен, возвращаются все типы тарифов

### Пример запроса

```
GET https://kolomna-trams.ru/api/test?key=my_key&date=06.03.2022&type=bank_card
// Получить тарифы оплаты банковской картой на 6 марта 2022 г.
```

### Ответ

Успешный ответ возвращает JSON-объект со следующей структурой:

```json
{
  "ok": "true",
  "result":
    [
      {
        "type" : "bank_card",
        "passengers" : "all",
        "price" : 40
        "description" : "Оплата проезда по банковской карте."
      },
      // другие тарифы
    ]
}
```