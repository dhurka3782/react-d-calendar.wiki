### API Reference

#### Calendar Component
The main ```<Calendar />``` component.

Props
| Prop                   | Type                                     | Default        | Description                                |
| ---------------------- | ---------------------------------------- | -------------- | ------------------------------------------ |
| `date`                 | `Date`                                   | `new Date()`   | Initial date to display.                   |
| `activeStartDate`      | `Date`                                   | `undefined`    | Controlled start date for the calendar view. |
| `defaultActiveStartDate` | `Date`                                 | `undefined`    | Default start date if `activeStartDate` is not provided. |
| `value`                | `Date \| [Date, Date]`                   | `undefined`    | Controlled selected date or range.         |
| `defaultValue`         | `Date \| [Date, Date]`                   | `undefined`    | Default selected date or range if `value` is not provided. |
| `defaultView`          | `'day' \| 'month' \| 'year' \| 'decade'` | `'month'`      | Initial view mode.                         |
| `disableDate`          | `(date: Date) => boolean`                | `undefined`    | Function to disable specific dates.        |
| `disableYear`          | `(year: number) => boolean`              | `undefined`    | Function to disable specific years.        |
| `disableMonth`         | `(monthDate: Date) => boolean`           | `undefined`    | Function to disable specific months.       |
| `onChange`             | `(value: Date \| [Date, Date]) => void`  | `undefined`    | Callback for date or range selection.      |
| `onClickMonth`         | `(date: Date) => void`                   | `undefined`    | Callback when a month is clicked.          |
| `onClickWeekNumber`    | `(week: number, date: Date) => void`     | `undefined`    | Callback when a week number is clicked.    |
| `onActiveStartDateChange` | `({ activeStartDate }: { activeStartDate: Date }) => void` | `undefined` | Callback for active start date changes. |
| `onViewChange`         | `({ view }: { view: 'day' \| 'month' \| 'year' \| 'decade' }) => void` | `undefined` | Callback for view changes. |
| `onDrillDown`          | `() => void`                             | `undefined`    | Callback when drilling down (e.g., month to day). |
| `onDrillUp`            | `() => void`                             | `undefined`    | Callback when drilling up (e.g., day to month). |
| `onRangeHover`         | `({ start, end }: { start: Date; end: Date \| null }) => void` | `undefined` | Callback for range hover events. |
| `tileClassName`        | `({ date, view }: { date: Date; view: string }) => string \| null` | `undefined` | Add custom classes to tiles. |
| `tileContent`          | `({ date, view, event }) => ReactNode`   | `undefined`    | Custom content for tiles.                  |
| `tileDisabled`         | `({ date }: { date: Date }) => boolean`  | `undefined`    | Disable specific tiles.                    |
| `customTileContent`    | `({ date, view, event }) => ReactNode`   | `undefined`    | Custom tile content for specific views.    |
| `onDateSelect`         | `function`                               | `() => {}`     | Callback when a date or range is selected. |
| `selectionMode`        | `'single' \| 'range'`                    | `'single'`     | Date selection mode.                       |
| `events`               | `Array<{ date, title?, type?, color? }>` | `[]`           | Events to display.                         |
| `renderEvent`          | `function`                               | `() => null`   | Custom render function for events.         |
| `tileContent`          | `function`                               | `undefined`    | Custom day tile content.                   |
| `tileClassName`        | `function`                               | `undefined`    | Add custom class to days.                  |
| `tileDisabled`         | `function`                               | `undefined`    | Disable specific dates.                    |
| `locale`               | `string`                                 | `'en-US'`      | Date formatting locale.                    |
| `dateFormat`           | `'mm/dd/yyyy' \| ...`                    | `'mm/dd/yyyy'` | Date format for display.                   |
| `weekdayFormat`        | `'short' \| 'full' \| 'minimal'`         | `'short'`      | Weekday label format.                      |
| `showDoubleView`       | `boolean`                                | `false`        | Show two months side-by-side.              |
| `showWeekNumbers`      | `boolean`                                | `false`        | Show week numbers.                         |
| `showNeighboringMonth` | `boolean`                                | `true`         | Show adjacent month days.                  |
| `defaultView`          | `'day' \| 'month' \| ...`                | `'month'`      | Initial view mode.                         |
| `maxDetail`            | `'day' \| 'month' \| ...`                | `'month'`      | Maximum zoom level.                        |
| `minDetail`            | `'day' \| 'month' \| ...`                | `'year'`       | Minimum zoom level.                        |
| `theme`                | `'light' \| 'dark'`                      | `'light'`      | Theme mode.                                |
| `customTheme`          | `object`                                 | `{}`           | Custom CSS variables.                      |
| `style`                | `object`                                 | `{}`           | Inline styles.                             |
| `className`            | `string`                                 | `''`           | Additional container class.                |
| `holidayDates`         | `Array<Date>`                            | `[]`           | Highlighted holidays.                      |
| `weekStartDay`         | `number`                                 | `1`            | Week start day (0 = Sunday).               |
| `onClickEvent`         | `function`                               | `undefined`    | Event click callback.                      |
| `selectOnEventClick`   | `boolean`                                | `true`         | Select date on event click.                |

#### Subcomponents
- Header: Renders navigation controls and date display.
- MonthView: Displays a month grid with days.
- YearView: Displays a grid of months in a year.
- DecadeView: Displays a grid of years in a decade.
- DayView: Displays detailed information for a single day.
- Day: Renders individual day tiles.

#### Types
See [types.ts](https://github.com/dhurka3782/react-d-calendar/blob/main/src/types.ts) for TypeScript definitions.

#### Utility Functions
- ```getDaysInMonth```: Returns days in a month for rendering.
- ```getWeeksInMonth```: Returns week numbers for a month.
- ```getDecadesInCentury```: Returns years in a century for decade view.

