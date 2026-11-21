# ElementHtml

`ElementHtml` — вспомогательный класс для создания и управления HTML-элементами без необходимости каждый раз напрямую обращаться к DOM API.

## Создание элемента

Для создания элемента используется конструктор с тремя аргументами:

- `tag` — HTML-тег. Типизируется через `keyof HTMLElementTagNameMap`.
- `className` — CSS-класс или массив классов (необязательный аргумент).
- `textContent` — текстовое содержимое (необязательный аргумент).

```ts
const title = new ElementHtml('h1', 'page-title', 'Memopedia');
```

Класс использует Generic, поэтому TypeScript автоматически определяет тип созданного HTML-элемента в зависимости от переданного тега.

Например, для `button` возвращается `HTMLButtonElement`, для `input` — `HTMLInputElement`.

## Получение HTML-элемента

Метод `getHtmlElement()` возвращает созданный DOM-элемент с сохранением его конкретного типа.

```ts
const button = new ElementHtml('button', 'btn', 'Click me');

const element = button.getHtmlElement();
element.disabled = true;
```

## Добавление дочерних элементов

Метод `appendChildNode()` позволяет добавлять экземпляр `ElementHtml` внутрь другого экземпляра.

```ts
const container = new ElementHtml('div', 'container');
const title = new ElementHtml('h1', 'title', 'Hello!');

container.appendChildNode(title);
```

## Управление CSS-классами

- `setClasses()` — добавляет один или несколько CSS-классов.
- `removeClass()` — удаляет указанный CSS-класс.

```ts
element.setClasses(['active', 'visible']);
element.removeClass('active');
```

Метод `setClasses()` принимает как одну строку, так и массив строк.

## Работа с текстом

Метод `setTextContent()` устанавливает или обновляет текстовое содержимое элемента.

```ts
element.setTextContent('Новый текст');
```

## Работа с событиями

- `addEventListener()` — добавляет обработчик события.
- `removeEventListener()` — удаляет ранее добавленный обработчик.

Оба метода принимают название события из `keyof HTMLElementEventMap` и обработчик типа `EventListener`.

```ts
const handleClick = (event: Event): void => {
  console.log('Клик!', event);
};

element.addEventListener('click', handleClick);
element.removeEventListener('click', handleClick);
```

Для корректного удаления обработчика необходимо передавать ту же функцию, которая использовалась при его добавлении.

## Удаление элемента

Метод `removeHtmlElement()` удаляет элемент из DOM.

```ts
element.removeHtmlElement();
```