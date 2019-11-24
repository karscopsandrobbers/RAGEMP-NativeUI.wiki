```js
const { Point, Menu, UIMenuItem } = require('nativeui');

const menu = new Menu('Test UI', 'Test UI Subtitle', new Point(50, 50));
const menuItem = new UIMenuItem('First menu item', 'My menu item has an ~r~awesome ~w~description!');
menu.AddItem(menuItem);
```