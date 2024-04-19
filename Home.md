# Примеры использования YellowQuery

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

<img src="https://github.com/mcarrowd/YellowQuery/assets/4023864/cc37e27c-f24c-4a14-bbb6-a6d8592a5111 " data-canonical-src="https://github.com/mcarrowd/YellowQuery/assets/4023864/cc37e27c-f24c-4a14-bbb6-a6d8592a5111 " width="600" height="450" />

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

<img src="https://github.com/mcarrowd/YellowQuery/assets/4023864/3fe85b63-3867-4a17-aed4-34498439e5fb " data-canonical-src="https://github.com/mcarrowd/YellowQuery/assets/4023864/3fe85b63-3867-4a17-aed4-34498439e5fb " width="600" height="450" />
