# Button
## Simple button example
``` javascript
import React from "react";
import { Button } from "./components/Button/Button";
import { ButtonVariant } from "./components/Button/ButtonVariant";
import { ButtonSize } from "./components/Button/ButtonSize";
import { Edit01 } from "./components/icons/index.js";

function App() {
    return (
        <Button leadingicon={<Edit01 />} variant={ButtonVariant.secondaryColor} size={ButtonSize.sm}>Edit</Button>
    );
}

export default App;
```
## Button props
| Name         | Type                | Default | Description                                         |
|--------------|---------------------|---------|-----------------------------------------------------|
| variant      | ButtonVariant enum  | primary | Change the appearence of the button                 |
| size         | ButtonSize enum     | sm      | Change the size of the button                       |
| disabled     | boolean             | false   | If set to false the button is disabled              |
| leadingicon  | element             |         | Icon that is before the text                        |
| trailingicon | element             |         | Icon that is after the text                         |
| onClick      | function            |         | Code that runs when clicked on the button           |
| className    | string              |         | Custom classes that needs to be added to the button |

## Button variants
* primary
* secondaryGray
* secondaryColor
* tertiaryGray
* tertiaryColor
* error

## Button sizes
* square
* sm
* md
* lg
* xl
* xxl