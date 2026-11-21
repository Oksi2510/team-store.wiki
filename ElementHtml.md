ElementHtml — вспомогательный класс для создания и управления HTML-элементами без необходимости каждый раз напрямую обращаться к DOM API

## Создание элемента

Для создания элемента необходимо передать три аргумента:

`tag` — HTML-тег.

`className` — CSS-класс или массив классов.

`textContent` — текстовое содержимое (необязательный аргумент).

```
const title = new ElementHtml('h1', 'page-title', 'Memopedia');
```

## Получение HTML-элемента

Метод `getHtmlElement()` возвращает созданный DOM-элемент.

```
const element = title.getHtmlElement();
```

## Добавление дочерних элементов

Метод `appendChildNode()` позволяет добавлять один экземпляр ElementHtml внутрь другого.

```
const container = new ElementHtml('div', 'container');
const title = new ElementHtml('h1', 'title', 'Hello!');

container.appendChildNode(title);
```

## Управление CSS-классами

`setClasses()` — добавляет один или несколько классов.

`removeClass()` — удаляет указанный класс.

```
element.setClasses(['active', 'visible']);
element.removeClass('active');
```

## Работа с текстом

Метод `setTextContent()` устанавливает или обновляет текстовое содержимое элемента.

```
element.setTextContent('Новый текст');
```

## Работа с событиями

`addEventListener()` — добавляет обработчик события.

`removeEventListener()` — удаляет ранее добавленный обработчик.

```
const handleClick = () => {
  console.log('Клик!');
};

element.addEventListener('click', handleClick);
element.removeEventListener('click', handleClick);
```

## Удаление элемента

Метод `removeHtmlElement()` удаляет элемент из DOM.

```
element.removeHtmlElement();
```