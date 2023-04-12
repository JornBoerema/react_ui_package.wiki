# Featured icon
## Simple featured icon example
``` javascript
import React from "react";
import { FeaturedIcon } from "./components/FeaturedIcon/FeaturedIcon";
import { FeaturedIconVariant } from "./components/FeaturedIcon/FeaturedIconVariant";

function App() {
    return (
        <FeaturedIcon variant={FeaturedIconVariant.success} />
    );
}

export default App;

```
## Tooltip props
| Name         | Type                     | Default | Description                                         |
|--------------|--------------------------|---------|-----------------------------------------------------|
| variant      | FeaturedIcon enum        |         | Change the variant of the featured icon             |
| icon         | element                  |         | Change the icon of the featured icon                |

## Featured icon variants
* success
* error
* warning