# Alert
## Simple alert example
``` javascript
import React from "react";
import { Alert } from "./components/Alert/Alert";
import { AlertVariant} from "./components/Alert/AlertVariant";

function App() {
    return (
        <Alert variant={AlertVariant.error} title="Error" content="Something went wrong"/>
    );
}

export default App;

```
## Alert props
| Name         | Type                     | Default | Description                                         |
|--------------|--------------------------|---------|-----------------------------------------------------|
| variant      | AlertVariant enum        |         | Change the variant of the alert                     |
| title        | string                   |         | Change the title of the alert                       |
| content      | string                   |         | Change the Content of the alert                     |

## Alert variants
* primary
* info
* error
* warning
* success