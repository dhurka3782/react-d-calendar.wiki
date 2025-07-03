### Basic Usage
Single Date Selection
```jsx
import { Calendar } from 'react-d-calendar';
import 'react-d-calendar/dist/styles.css';

function App() {
  return <Calendar onChange={(date) => console.log(date.toDateString())} />;
}
```

Range Selection
```jsx
import { Calendar } from 'react-d-calendar';
import 'react-d-calendar/dist/styles.css';

function App() {
  return (
    <Calendar
      selectionMode="range"
      onChange={(range) => console.log('Range:', range)}
    />
  );
}
```

Theme 
```jsx
import React from 'react';
import { Calendar } from 'react-d-calendar';
import 'react-d-calendar/dist/styles.css';

function App() {
  return (
    <Calendar
      theme="dark"
      onDateSelect={(date) => console.log('Selected date:', date.toDateString())}
    />
  );
}

export default App;
```

With Events
```jsx
import { Calendar } from 'react-d-calendar';
import 'react-d-calendar/dist/styles.css';

function App() {
  const events = [
    { date: new Date(2025, 5, 10), title: 'Meeting', type: 'meeting', color: '#22c55e' },
  ];

  return <Calendar events={events} />;
}
```