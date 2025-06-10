## Usage

### Basic Example

```jsx
import React from 'react';
import { Calendar } from 'react-d-calendar';
import 'react-d-calendar/dist/styles.css';

function App() {
  return <Calendar onDateSelect={(date) => console.log(date.toDateString())} />;
}

export default App;
```