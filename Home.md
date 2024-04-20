### Функции YellowQuery

Для использования в формулах доступны следующие функции.

#### Функция YQ

Функция возвращает результат выполнения запроса на языке 1С:Предприятие 8. Если результат запроса не содержит строк или содержит одну колонку и строку, результат выводится в виде обычного значения, в остальных случаях - в виде массива. Начиная с Excel версии  2021, массив автоматически [переносится](https://support.microsoft.com/en-us/office/dynamic-array-formulas-and-spilled-array-behavior-205c6b06-03ba-4151-89a1-87a7eb36e531) в смежные ячейки. В ранних версиях Excel область ячеек для вывода массива задается [вручную](https://support.microsoft.com/en-us/office/guidelines-and-examples-of-array-formulas-7d94a64e-3ff3-4686-9372-ecfd5caa57c7).

##### Синтаксис

**YQ(Base; QueryText[; Params])**

Например:

    =YQ("e1c://filev/o/Tests/ib";"выбрать первые 1 спр.наименование из справочник.контрагенты как спр где спр.ИНН = &ИНН";"ИНН";"1234567890")
    =YQ("e1c://server/MyServer/MyBase";"выбрать спр.ссылка, спр.наименование из справочник.пользователи как спр")

| Имя аргумента | Описание |
|-----|-----|
| Base (обязательный) | Навигационная ссылка информационной базы 1С, к которой выполняется запрос. Например, для файловой базы - e1c://filev/с/Path/To/My/Base, для клиент-серверного варианта - e1c://server/MyServer/MyBase |
| QueryText (обязательный) | Текст запроса на языке 1С. Например, выбрать первые 10 спр.наименование из справочник.пользователи как спр |
| Params | Произвольное число параметров запроса. Параметры задаются парами имя;значение.|

##### Демо

<img src="https://github.com/mcarrowd/YellowQuery/assets/4023864/ea602231-87f2-4422-a7b5-a1b45bee14f8 " data-canonical-src="https://github.com/mcarrowd/YellowQuery/4023864/ea602231-87f2-4422-a7b5-a1b45bee14f8 " width="600" height="450" />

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

##### Демо

<img src="https://github.com/mcarrowd/YellowQuery/assets/4023864/cc37e27c-f24c-4a14-bbb6-a6d8592a5111 " data-canonical-src="https://github.com/mcarrowd/YellowQuery/assets/4023864/cc37e27c-f24c-4a14-bbb6-a6d8592a5111 " width="600" height="450" />

#### Функция REFP
Функция получает представление ссылки.

##### Синтаксис

**REFP(Reference)**

Например:

    =REFP("e1c://filev/o/Tests/ib#e1cib/data/Справочник.Контрагенты?ref=979a50ebf628462e11eedfb52fb803ac")

| Имя аргумента | Описание |
|-----|-----|
| Reference (обязательный) | Внешняя навигационная ссылка объекта, для которого требуется получить представление |

##### Демо

<img src="https://github.com/mcarrowd/YellowQuery/assets/4023864/3fe85b63-3867-4a17-aed4-34498439e5fb " data-canonical-src="https://github.com/mcarrowd/YellowQuery/assets/4023864/3fe85b63-3867-4a17-aed4-34498439e5fb " width="600" height="450" />
