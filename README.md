# Attribute Templates for OpenCart

Create, manage and apply reusable attribute templates for products in your OpenCart store. This speeds up adding new products and keeps attribute values consistent.

The module works through OpenCart events and does not modify core files.

## Key Features

*   **Create Templates**: Attribute templates with predefined values for each language.
*   **Import from Products**: Build a template from the attributes of existing products.
*   **Quick Application**: Pick a template on the product form's attribute tab and click `+`. Attributes already on the product are skipped.
*   **Attribute Value Suggestions**: Under each value field a search box filters the values already used for that attribute in other products. Values are sorted by usage count, which is shown next to each value. Suggestions can be switched off, and the number of values (default 1000) and maximum value length (default 255) are set in the module settings.
*   **Import and Export Templates**: Move templates between stores as a JSON file. Attributes are matched by name and languages by code, so IDs may differ between stores; values whose attribute or language is missing are skipped and reported.
*   **Multilingualism**: Values are stored per language. Interface languages: Russian, English, Ukrainian.
*   **Data Validation**: Unique names, required fields, duplicate attributes.

## Requirements

*   OpenCart 3.x (tested on LiveStore 3.0.4.6)
*   PHP 7.0 or higher, MySQL 5.6 or higher

## Installation

1.  Go to `Extensions` -> `Installer`, click `Upload` and select `attribute_template.ocmod.zip`.
2.  Go to `Extensions` -> `Extensions`, choose `Modules`.
3.  Find `Attribute Template Manager` and click `Install`. The module is enabled after installation; the status can be changed with `Edit`.

Installing the module creates the tables `attribute_template` and `attribute_template_value`, registers two events (`admin/view/common/column_left/before` for the menu item and `admin/view/common/header/before` for the product form script) and grants the current user group access to the module pages. Uninstalling removes the tables, events and permissions. No modification refresh is needed.

## Usage

1.  Go to `Catalog` -> `Attribute Templates` and create a template with the attributes you need.
2.  Open a product, switch to the attributes tab, select the template and click `+`.
3.  Edit the inserted values if needed. Use the drop-down under a value field to reuse a value from other products.

---

# Шаблоны атрибутов для OpenCart

Создавайте, редактируйте и применяйте переиспользуемые шаблоны атрибутов для товаров. Это ускоряет добавление товаров и делает значения атрибутов единообразными.

Модуль работает на событиях OpenCart и не изменяет файлы ядра.

## Основные возможности

*   **Создание шаблонов**: шаблоны атрибутов с заранее заданными значениями для каждого языка.
*   **Импорт из товаров**: шаблон из атрибутов существующих товаров.
*   **Быстрое применение**: выберите шаблон на вкладке атрибутов формы товара и нажмите `+`. Атрибуты, которые уже есть у товара, пропускаются.
*   **Подсказки значений атрибутов**: под каждым полем значения поле поиска по значениям, уже использованным для этого атрибута в других товарах. Значения отсортированы по частоте использования, рядом показано количество. Подсказки можно отключить, количество значений (по умолчанию 1000) и максимальная длина (по умолчанию 255) задаются в настройках модуля.
*   **Импорт и экспорт шаблонов**: перенос шаблонов между магазинами в JSON-файле. Атрибуты сопоставляются по названию, языки по коду, поэтому ID в магазинах могут различаться; значения, для которых нет атрибута или языка, пропускаются и учитываются в отчёте.
*   **Многоязычность**: значения хранятся по языкам. Языки интерфейса: русский, английский, украинский.
*   **Проверка данных**: уникальные названия, обязательные поля, дубли атрибутов.

## Требования

*   OpenCart 3.x (проверено на LiveStore 3.0.4.6)
*   PHP 7.0 или выше, MySQL 5.6 или выше

## Установка

1.  Перейдите в `Дополнения` -> `Установка дополнений`, нажмите `Загрузить` и выберите `attribute_template.ocmod.zip`.
2.  Перейдите в `Дополнения` -> `Дополнения`, выберите `Модули`.
3.  Найдите `Менеджер шаблонов атрибутов` и нажмите `Установить`. После установки модуль включён, статус можно изменить в `Редактировать`.

При установке модуля создаются таблицы `attribute_template` и `attribute_template_value`, регистрируются два события (`admin/view/common/column_left/before` для пункта меню и `admin/view/common/header/before` для скрипта формы товара) и текущей группе пользователей выдаются права на страницы модуля. При удалении таблицы, события и права удаляются. Обновлять модификаторы не нужно.

## Использование

1.  Перейдите в `Каталог` -> `Шаблоны атрибутов` и создайте шаблон с нужными атрибутами.
2.  Откройте товар, перейдите на вкладку атрибутов, выберите шаблон и нажмите `+`.
3.  При необходимости отредактируйте вставленные значения. Выпадающий список под полем значения позволяет взять значение из других товаров.

---

# Шаблони атрибутів для OpenCart

Створюйте, редагуйте та застосовуйте шаблони атрибутів для товарів. Це прискорює додавання товарів і робить значення атрибутів єдиними.

Модуль працює на подіях OpenCart і не змінює файли ядра.

## Основні можливості

*   **Створення шаблонів**: шаблони атрибутів із заздалегідь заданими значеннями для кожної мови.
*   **Імпорт з товарів**: шаблон з атрибутів наявних товарів.
*   **Швидке застосування**: оберіть шаблон на вкладці атрибутів форми товару й натисніть `+`. Атрибути, які вже є в товару, пропускаються.
*   **Підказки значень атрибутів**: під кожним полем значення поле пошуку за значеннями, що вже використовувалися для цього атрибута в інших товарах. Значення відсортовані за частотою використання, поруч показано кількість. Підказки можна вимкнути, кількість значень (за замовчуванням 1000) і максимальна довжина (за замовчуванням 255) задаються в налаштуваннях модуля.
*   **Імпорт та експорт шаблонів**: перенесення шаблонів між магазинами у JSON-файлі. Атрибути зіставляються за назвою, мови за кодом, тому ID у магазинах можуть відрізнятися; значення, для яких немає атрибута чи мови, пропускаються й враховуються у звіті.
*   **Багатомовність**: значення зберігаються за мовами. Мови інтерфейсу: російська, англійська, українська.
*   **Перевірка даних**: унікальні назви, обов'язкові поля, дублі атрибутів.

## Вимоги

*   OpenCart 3.x (перевірено на LiveStore 3.0.4.6)
*   PHP 7.0 або вище, MySQL 5.6 або вище

## Встановлення

1.  Перейдіть до `Додатки` -> `Встановлення додатків`, натисніть `Завантажити` й оберіть `attribute_template.ocmod.zip`.
2.  Перейдіть до `Додатки` -> `Додатки`, оберіть `Модулі`.
3.  Знайдіть `Менеджер шаблонів атрибутів` і натисніть `Встановити`. Після встановлення модуль увімкнено, статус можна змінити в `Редагувати`.

Під час встановлення модуля створюються таблиці `attribute_template` та `attribute_template_value`, реєструються дві події (`admin/view/common/column_left/before` для пункту меню та `admin/view/common/header/before` для скрипта форми товару), а поточній групі користувачів надаються права на сторінки модуля. Під час видалення таблиці, події та права видаляються. Оновлювати модифікатори не потрібно.

## Використання

1.  Перейдіть до `Каталог` -> `Шаблони атрибутів` і створіть шаблон з потрібними атрибутами.
2.  Відкрийте товар, перейдіть на вкладку атрибутів, оберіть шаблон і натисніть `+`.
3.  За потреби відредагуйте вставлені значення. Випадний список під полем значення дає змогу взяти значення з інших товарів.
