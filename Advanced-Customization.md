### Advanced Customization

#### Theming
#### Use the theme prop to switch between light, dark, or system-adaptive themes:
```jsx
<Calendar theme="dark" />
<Calendar theme="system" />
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
Custom Day Tiles:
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