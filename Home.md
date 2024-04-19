# Примеры использования

#### Функция REFA

Функция получает значение реквизита ссылки.

##### Синтаксис

**REFA(Reference; AttributeName)**

Например:

    =REFA("e1c://filev/o/Tests/ib#e1cib/data/Справочник.Контрагенты?ref=979a50ebf628462e11eedfb52fb803ac";"Код")

| Имя аргумента | Описание |
|-----|-----|
| Reference (обязательный) | Внешняя навигационная ссылка объекта, значение реквизита которого требуется получить |
| AttributeName (обязательный) | Имя реквизита объекта, значение которого требуется получить |

##### Демонстрация

<img src="https://github.com/mcarrowd/YellowQuery/assets/4023864/8f01d94c-585d-44de-a1ca-594b9033c131 " data-canonical-src="https://github.com/mcarrowd/YellowQuery/assets/4023864/8f01d94c-585d-44de-a1ca-594b9033c131 " width="600" height="450" />

## Функция REFP
Функция получает представление ссылки.

##### Синтаксис

**REFP(Reference)**

Например:

    =REFP("e1c://filev/o/Tests/ib#e1cib/data/Справочник.Контрагенты?ref=979a50ebf628462e11eedfb52fb803ac")

| Имя аргумента | Описание |
|-----|-----|
| Reference (обязательный) | Внешняя навигационная ссылка объекта, для которого требуется получить представление |

##### Демонстрация

<img src="https://github.com/mcarrowd/YellowQuery/assets/4023864/e127ce18-29ec-444b-8c43-f998e7a2ab7a " data-canonical-src="https://github.com/mcarrowd/YellowQuery/assets/4023864/e127ce18-29ec-444b-8c43-f998e7a2ab7a " width="600" height="450" />
