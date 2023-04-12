# Breadcrumb
## Simple tooltip example
``` javascript
import React from "react";
import { Breadcrumb } from "./components/Breadcrumb";

function App() {
    return (
	<Breadcrumb items={[{ title: "Page 1" }, { title: "Page 2" }]} />
    );
}

export default App;
```
## Breadcumb props
| Name         | Type       | Default | Description                                         |
|--------------|------------|---------|-----------------------------------------------------|
| items        | array      |         | The items of the breadcrumb                         |
| className    | string     |         | Custom classes that needs to be added to the tooltip|

## Items array props
| Name         | Type       | Default | Description                                         |
|--------------|------------|---------|-----------------------------------------------------|
| title        | string     |         | Change the title of the breadcrumb item             |
| onClick      | void       |         | What happens when you click on the breadcrumb item  |