# Метод: Получить случайного котика

Этот метод возвращает список объектов с информацией об изображении.

**URL:** `GET https://api.thecatapi.com/v1/images/search`

## Параметры запроса

| Параметр | Тип | Обязательно | Описание |
| :--- | :--- | :---: | :--- |
| `limit` | int | Нет | Количество возвращаемых картинок (макс. 10). |
| `size` | string | Нет | Размер картинки (`small`, `med`, `full`). |
| `mime_types` | string | Нет | Тип файла (например, `jpg,gif`). |

## Пример ответа

Сервер возвращает массив JSON объектов:

```json
[
  {
    "id": "Hb2",
    "url": "[https://cdn2.thecatapi.com/images/Hb2.jpg](https://cdn2.thecatapi.com/images/Hb2.jpg)",
    "width": 500,
    "height": 350
  }
]

---
