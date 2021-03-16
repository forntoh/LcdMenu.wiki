| Name | Description | Params | Return type |
|:----:|-------------|--------|:-----------:|
| `setupLcdWithMenu` | Call this function in `setup()` to initialize the LCD and the<br>custom characters used as up and down arrows | `...` | `void` |
| `setSubMenu` | Call this function to set sub menu items for any main menu item | `uint8_t position`<br>`MenuItem* items` | `void` |
| `buildSubMenu` | Builder function for a sub menu<br>this functions appends a header and a footer to the final item list | `MenuItem* items`<br>`uint8_t size` | `void` |
| `up` | Execute an "up press" on menu |  | `void` |
| `down` | Execute a "down press" on menu |  | `void` |
| `enter` | Execute an "enter" action on menu |  | `void` |
| `back` | Execute a "backpress" action on menu |  | `void` |
| `setText` | Display text at the cursor position _(used for `Input` type menu items)_ | `String text` | `void` |
| `getCursorPosition` | Get the current cursor position |  | `uint8_t` |
| `displayNotification` | Show a message at the bottom of the screen  | `char* message`<br>`unsigned int duration` | `void` |
| `updateTimer` | Executes any delayed task when appropriate time reaches |  | `void` |
| `getItemAt` | Get a `MenuItem` at position | `uint8_t position` | `MenuItem*` |