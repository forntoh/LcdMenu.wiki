This is a basic example, it will show you how to use callback functions in the LcdMenu library.

Callbacks can be used with menu items of type `ItemCommand` or `ItemToggle`

### Requirements
- 4x4 Keypad
- LcdDisplay

### Usage
Building from a list of string

```cpp
// List
char* names[] = {"TP-LINK_AP_F558", "iH2K-7539", "KTA-CONNECT", "SM-G955U241"};

// Create the items
MenuItem myItems[4];

// Loop through list and add each item to the menu
for (uint8_t i = 0; i < 4; i++) {
    // Create MenuItem to be added
    MenuItem wifiParamsMenu[] = {MenuItem(names[i]),
                                 ItemInput("Pass", "", NULL)};
    // Insert MenuItem into array
    myItems[i] = ItemSubMenu(names[i], menu.buildSubMenu(wifiParamsMenu, 2));
}
menu.setSubMenu(1, menu.buildSubMenu(myItems, 4));
```

### Code

```cpp

```

### Circuit

![Circuit](https://github.com/forntoh/LcdMenu/blob/master/examples/circuit.png)