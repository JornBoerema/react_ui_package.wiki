# Button
## Simple button example
``` javascript
import Button from "./components/Button.tsx";
import { Edit01 } from "./components/icons/index";

function App() {
    return (
        <Button title={"Edit"} leadingicon={<Edit01 />} variant="secondary-color" size="sm" />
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
* secondary-gray
* secondary-color
* tertiary-gray
* tertiary-color
* error

## Button sizes
* square
* sm
* md
* lg
* xl
* xxl