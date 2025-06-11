
### Custom Theming
```jsx
<Calendar
  customTheme={{
    primary: '#4b6cb7',
    accent: '#48bb78',
    daySize: '48px',
  }}
/>
```
### Custom Styles

```css
.calendar {
  --primary-color: #2a4365;
  --accent-color: #22c55e;
  --day-size: 48px;
}

.custom-calendar .calendar-day:hover {
  background-color: #f0f4f8;
}
```
```jsx
<Calendar className="calendar" />
```
### Custom Event Rendering

```jsx
const renderEvent = ({ event, date }) => (
  <span className="custom-event" style={{ backgroundColor: event.color }}>
    {event.title}
  </span>
);

<Calendar events={events} renderEvent={renderEvent} />
```
### Custom Footer

```jsx
const customFooter = ({ selectedValue }) => (
  <div style={{ padding: '10px', textAlign: 'center' }}>
    Selected: {selectedValue ? selectedValue.toDateString() : 'None'}
  </div>
);

<Calendar renderCustomFooter={customFooter} />
```
### Dynamic Event Loading
Implement lazy loading for events to improve performance with large datasets:

```jsx
const fetchEvents = async (startDate, endDate) => {
  return await new Promise((resolve) =>
    setTimeout(() => resolve([{ date: new Date(), title: 'Dynamic Event' }]), 1000)
  );
};

function App() {
  const [events, setEvents] = React.useState([]);
  const handleActiveStartDateChange = async ({ activeStartDate }) => {
    const newEvents = await fetchEvents(activeStartDate, new Date(activeStartDate.getFullYear(), activeStartDate.getMonth() + 1, 0));
    setEvents(newEvents);
  };

  return <Calendar events={events} onActiveStartDateChange={handleActiveStartDateChange} />;
}
```
### Range Selection with Validation
Add custom validation for range limits:

```jsx

const validateRange = (start, end) => {
  const diffDays = Math.ceil((end - start) / (1000 * 60 * 60 * 24));
  return diffDays <= 30;
};

function App() {
  const handleDateSelect = (range) => {
    if (Array.isArray(range) && range.length === 2 && validateRange(range[0], range[1])) {
      console.log('Valid range selected:', range);
    } else {
      alert('Range exceeds 30 days!');
    }
  };

  return <Calendar selectionMode="range" onDateSelect={handleDateSelect} />;
}
```

### Integration with Form Libraries
Integrate with Formik for form handling:

```jsx
import { useFormik } from 'formik';

function App() {
  const formik = useFormik({
    initialValues: { checkIn: null, checkOut: null },
    onSubmit: (values) => console.log(values),
  });

  return (
    <form onSubmit={formik.handleSubmit}>
      <Calendar
        selectionMode="range"
        onDateSelect={(range) => {
          formik.setFieldValue('checkIn', range[0]);
          formik.setFieldValue('checkOut', range[1]);
        }}
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```
