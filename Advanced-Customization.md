### Advanced Customization

#### Theming
Customize the calendar with customTheme:
```jsx
<Calendar
  customTheme={{
    'background-color': '#1a202c',
    'text-color': '#e2e8f0',
    'primary-color': '#63b3ed',
  }}
/>
```
#### Custom CSS
Override styles with CSS variables or classes:

```css
.custom-calendar {
  --primary-color: #2a4365;
}
.custom-calendar .calendar-day:hover {
  background: #f0f4f8;
}
```
#### Custom Rendering
Custom Day Tiles
```jsx
const tileContent = ({ date }) => (
  <span style={{ color: date.getDate() % 2 === 0 ? 'blue' : 'red' }}>
    {date.getDate()}
  </span>
);

<Calendar tileContent={tileContent} 
```
#### Custom Events
```jsx
const renderEvent = ({ event }) => (
  <span className="event" style={{ backgroundColor: event.color }}>
    {event.title}
  </span>
);

<Calendar events={events} renderEvent={renderEvent} />
```
#### Custom Header
```jsx
const renderHeader = ({ date, onChange }) => (
  <div>
    <button onClick={() => onChange(new Date(date.setMonth(date.getMonth() - 1)))}>Prev</button>
    <span>{date.toLocaleString('en-US', { month: 'long', year: 'numeric' })}</span>
    <button onClick={() => onChange(new Date(date.setMonth(date.getMonth() + 1)))}>Next</button>
  </div>
);

<Calendar renderHeader={renderHeader} 
```
#### Disabling Dates
Disable specific dates, years, or months:
```jsx
<Calendar
  disableDate={(date) => date.getDay() === 0} // Disable Sundays
  customDisabledDates={[new Date(2025, 5, 10)]}
  customDisabledYears={[2023]}
  customDisabledMonths={[{ year: 2025, month: 5 }]}
  disableBeforeToday={true}
/>
```