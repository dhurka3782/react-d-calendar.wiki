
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