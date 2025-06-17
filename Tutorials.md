### Tutorials

#### Building a Date Picker
Learn how to create a date picker with react-d-calendar:
```jsx
import { useState } from 'react';
import { Calendar } from 'react-d-calendar';

function DatePicker() {
  const [selectedDate, setSelectedDate] = useState(null);

  return (
    <Calendar
      value={selectedDate}
      onChange={setSelectedDate}
      tileContent={({ date }) => (
        <span style={{ fontWeight: date.toDateString() === selectedDate?.toDateString() ? 'bold' : 'normal' }}>
          {date.getDate()}
        </span>
      )}
    />
  );
}
```
#### Creating a Scheduling App
Integrate events and range selection for a scheduling app:

```jsx
import { Calendar } from 'react-d-calendar';

function Scheduler() {
  const events = [
    { date: new Date(2025, 5, 10), title: 'Team Sync', type: 'meeting', color: '#22c55e' },
  ];

  return (
    <Calendar
      selectionMode="range"
      events={events}
      renderEvent={({ event }) => <span style={{ background: event.color }}>{event.title}</span>}
      onChange={(range) => console.log('Scheduled:', range)}
    />
  );
}
```
#### Internationalization
Support multiple languages:

```jsx
<Calendar
  locale="fr-FR"
  formatMonth={(date) => date.toLocaleString('fr-FR', { month: 'long' })}
  formatWeekday={(date) => date.toLocaleString('fr-FR', { weekday: 'short' })}
/>
```