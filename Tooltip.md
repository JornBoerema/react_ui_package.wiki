# Tooltip
## Simple tooltip example
``` javascript
import React from "react";
import { Button } from "./components/Button/Button";
import { ButtonVariant } from "./components/Button/ButtonVariant";
import { ButtonSize } from "./components/Button/ButtonSize";
import { Tooltip } from "./components/Tooltip/Tooltip";
import { TooltipPosition } from "./components/Tooltip/TooltipPosition";

function App() {
    return (
        <Tooltip title="Submit" position={TooltipPosition.top}>
            <Button variant={ButtonVariant.secondaryColor} size={ButtonSize.sm}>Submit</Button>
	</Tooltip>
    );
}

export default App;

```
## Tooltip props
| Name         | Type                     | Default | Description                                         |
|--------------|--------------------------|---------|-----------------------------------------------------|
| title        | string                   | primary | Change the title of the tooltip                     |
| position     | TooltipPosition enum     | sm      | Change the position of the tooltip                  |
| className    | string                   |         | Custom classes that needs to be added to the tooltip|

## Tooltip positions
* top
* bottom
* left
* right