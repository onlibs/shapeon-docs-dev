# Calendar

The events of a month, on a time engine of our own (no date library). An event of several days is one bar across them, an event has its own time zone, and a day with more events than fit shows "+2 more".

React:

```tsx
import { Calendar, type CalendarEventData } from '@shapeon/react/calendar'
import { useState } from 'react'

const events: CalendarEventData[] = [
  { value: 'trip', label: 'Trip to Samarkand', start: '2027-01-08', end: '2027-01-11' },
  { value: 'plan', label: 'Planning', start: '2027-01-05T09:00', end: '2027-01-05T10:00' },
  { value: 'lunch', label: 'Team lunch', start: '2027-01-05T12:30' },
  { value: 'review', label: 'Design review', start: '2027-01-05T15:00', color: '#e11d48' },
  { value: 'call', label: 'Call the bank', start: '2027-01-05T17:00' },
  { value: 'off', label: 'Day off', start: '2027-01-14' },
  { value: 'report', label: 'Monthly report', start: '2027-01-29T11:00', color: '#16a34a' },
]

export function Month() {
  const [picked, setPicked] = useState<CalendarEventData>()
  return (
    <>
      <Calendar events={events} defaultDate="2027-01-05" onEventClick={setPicked} />
      <p>{picked ? `Picked: ${picked.label}` : 'Pick an event'}</p>
    </>
  )
}
```

Vue:

```vue
<script setup lang="ts">
import { Calendar, type CalendarEventData } from '@shapeon/vue/calendar'
import { ref } from 'vue'

const events: CalendarEventData[] = [
  { value: 'trip', label: 'Trip to Samarkand', start: '2027-01-08', end: '2027-01-11' },
  { value: 'plan', label: 'Planning', start: '2027-01-05T09:00', end: '2027-01-05T10:00' },
  { value: 'lunch', label: 'Team lunch', start: '2027-01-05T12:30' },
  { value: 'review', label: 'Design review', start: '2027-01-05T15:00', color: '#e11d48' },
  { value: 'call', label: 'Call the bank', start: '2027-01-05T17:00' },
  { value: 'off', label: 'Day off', start: '2027-01-14' },
  { value: 'report', label: 'Monthly report', start: '2027-01-29T11:00', color: '#16a34a' },
]
const picked = ref<CalendarEventData>()
</script>

<template>
  <Calendar :events="events" default-date="2027-01-05" @event-click="picked = $event" />
  <p>{{ picked ? `Picked: ${picked.label}` : 'Pick an event' }}</p>
</template>
```

## When to use

Use `Calendar` to show events by their days: meetings, bookings, shifts, the days off of a team. To pick a day or a range in a form, use a [DatePicker](https://shapeon.onlibs.dev/components/date-picker); for a list of rows to sort and filter, use a [DataTable](https://shapeon.onlibs.dev/components/data-table).

## Examples

### Try the options

Choose where a week starts, the clock and how many events a day shows, and copy the code: only what differs from the defaults is written.

### Events

Each event has a `value`, a `label` and a `start`, and may have an `end`, a `timeZone`, a `color` and `disabled`. Other fields stay on it and come back with it.

- A day alone, `2027-01-05`, makes an all-day event; its `end` is its last day, included: `{ start: '2027-01-08', end: '2027-01-11' }` is Friday to Monday. An all-day event is on the same days in every time zone.
- A time, `2027-01-05T09:00`, is the wall time of the event's `timeZone`, or of the calendar's. Its `end` is not included: an event of 9:00 to 10:00 ends at 10:00. With `Z` or an offset (`…T09:00:00Z`, `…T14:00+05:00`) or as a `Date`, it is one moment.
- Without an `end`, an event ends as it starts.

An event of one day is a line with a dot of its colour, its name and its time. An event of several days, or of a whole day, is a bar; a bar that goes on into the next week goes on in its row, with an open end. `color` takes a CSS colour, as `#2563eb`, `rgb(…)`, `oklch(…)` or `var(--brand)`; anything else is left out, with a warning in development. `onEventClick` gets the event when it is clicked or pressed with Enter; a `disabled` event is shown and not told.

### The month shown

`date` (React, with `onDateChange`) or `v-model:date` (Vue) is the day the calendar is on, as `2027-01-05`: its month is shown. `defaultDate` is the day at first; without either, today. The buttons of the header go to the month before, the month after and today, as do `goToPrev`, `goToNext` and `goToToday`; the arrow keys go on past the days shown into the next month.

### Time zones

`timeZone` is the zone the calendar shows its events in; without it, the browser's. An event with a `timeZone` of its own keeps its times there and is shown in the calendar's: a call at 9:00 in New York is at 19:00 in Tashkent. A time that a zone skips, such as 2:30 on the night the clocks go forward, is read as the time after the jump; a time it has twice is read as the first.

```ts
{ value: 'call', label: 'Call with New York', start: '2027-01-06T09:00', timeZone: 'America/New_York' }
```

### A busy day

A day shows up to `maxEvents` events, 3 by default; past that, its last place says "+2 more". Pressing it shows every event of its week and becomes "Show less". `Infinity` shows them all: each week is then as tall as its busiest day.

### Words and languages

The names of months and days come from the provider's texts in English, Uzbek and Russian, and for another `locale` from `Intl`. A week starts on the day of the language, or on `startOfWeek` (0 for Sunday, 1 for Monday); times are in the clock of the language, or of `hourCycle` (12 or 24).

### On the server

The calendar is drawn on the server, with its days and events. The browser's time zone and today are not known there, so until the calendar is on the page it shows its times in UTC and marks no day as today; then it takes the browser's zone and marks today. The server's HTML and the browser's first render are the same, so there is no mismatch. Give a server-drawn calendar `timeZone` and `date` or `defaultDate`: it is then the same from the first paint, and in development the server asks for them.

### Your own markup

The parts are `CalendarRoot`, `CalendarHeader`, `CalendarTitle`, `CalendarPrevTrigger`, `CalendarNextTrigger`, `CalendarTodayTrigger`, `CalendarGrid`, `CalendarWeekday`, `CalendarWeek`, `CalendarDay`, `CalendarDayNumber`, `CalendarEvent` and `CalendarMore`. Without children, the root draws the header and the grid, the grid its weeks, a week its days, and a day its number, its events and its "+2 more". A week takes its `week`, a day and its number their `day`, and an event its `event`, from the `weeks` of the calendar. `renderEvent` (React) or the `event` slot (Vue) draws the content of each event; keep its name and time in it, in that order, as the name for screen readers has them. `useCalendar` gives the attributes for your own elements; then also render `getInstructionsProps` with the `instructions` in it.

## Accessibility

| Key | Does |
|---|---|
| ←, → | The day before or after; right to left with `dir="rtl"`. |
| ↑, ↓ | The same day of the week before or after. On an event: the one above or below. |
| Home, End | The first or last day of the week. On an event: the first or last of the day. |
| Page Up, Page Down | The month before or after; with Shift, the year. |
| Enter, Space | On a day: goes to its events. On an event: tells `onEventClick`. On "+2 more": shows the week. |
| Escape | From an event, back to its day. |
| Tab | Leaves the grid; it is one stop, and Tab back comes to the same day. |

The grid is a `grid` named by the month, with a column header for each day of the week, and hidden instructions with `aria-describedby`. The number of a day is the button the keys move to, named by the whole date and how many events it has, "Tuesday, January 5, 2027, 4 events"; today has `aria-current="date"`. An event is a button named by its name and its time or days, "Planning, 09:00 AM to 10:00 AM"; a bar is named once by all its days. Each name has the words the button shows, in their order, so one who speaks to the page finds it by them. "+2 more" says which day it is for and has `aria-expanded`. The month's title is a live region, so a screen reader says the new month. The words are in the texts of the provider, in English, Uzbek and Russian.

## Styling

| Part | Element | States |
|---|---|---|
| `calendar-root` | `<div>` | |
| `calendar-header` | `<div>` | |
| `calendar-title` | `<div>` | `aria-live="polite"` |
| `calendar-prev-trigger` | `<button>` | |
| `calendar-next-trigger` | `<button>` | |
| `calendar-today-trigger` | `<button>` | |
| `calendar-grid` | `<div>` | `role="grid"` |
| `calendar-head` | `<div>` | `role="row"` |
| `calendar-weekday` | `<div>` | `data-weekday` (0 for Sunday) |
| `calendar-week` | `<div>` | `data-expanded`; `--shapeon-calendar-slots`, the rows of events it holds |
| `calendar-day` | `<div>` | `data-date`, `data-weekday`, `data-outside`, `data-today`, `data-focused` |
| `calendar-day-number` | `<button>` | `data-date`, `data-day`, `aria-current="date"` for today |
| `calendar-event` | `<button>` | `data-all-day`, `data-timed`, `data-starts-before`, `data-ends-after`, `data-colored`, `data-disabled`; `--shapeon-calendar-slot`, its row, `--shapeon-calendar-span`, its days, and `--shapeon-calendar-event-color` |
| `calendar-event-title` | `<span>` | |
| `calendar-event-time` | `<span>` | |
| `calendar-more` | `<button>` | `data-expanded`; `--shapeon-calendar-slot` |
| `calendar-instructions` | `<div>` | `hidden` |

The weeks are rows of seven days. An event stands in its day by its row, `--shapeon-calendar-slot`, and a bar reaches across `--shapeon-calendar-span` days; a day makes room for `--shapeon-calendar-slots` rows. The kit sets their sizes with `--shapeon-calendar-event-height` (1.375rem), `--shapeon-calendar-event-gap` (2px) and `--shapeon-calendar-number-height` (1.75rem). Days of the months around are muted, and the number of today is on the accent. A bar is tinted with its colour, with a stripe of it at its start; an event of one day has a dot of its colour, and its time stays at its end while a long name is cut.

## API

### Calendar

A whole calendar in one element: the month of a day, with its events.

React:

| Prop | Type | Description |
|---|---|---|
| `onDateChange` | `(date: IsoDate) => void` | Called with the day the calendar goes to: the month before or after, today, or a day the keys went to. |
| `events` | `readonly Event[]` | The events. Each `value` once: it names the event. |
| `date` | `string` | The day the calendar is on: its month is shown. Set it together with the change handler to control it. Default: today. |
| `defaultDate` | `string` | The day at first, when `date` is not set. |
| `timeZone` | `string` | The time zone the calendar shows the events in, as `Asia/Tashkent`. Default: the browser's, once the calendar is on the page; UTC on the server and in the first render over its HTML. With server rendering, give it: the server and the browser then draw the same times. |
| `locale` | `string` | The language of the names of months and days, as for `Intl`. Default: the provider's, else `en-US`. |
| `startOfWeek` | `number` | The first day of a week: 0 for Sunday, 1 for Monday. Default: from `locale`. |
| `hourCycle` | `12 \| 24` | A 12-hour clock with AM and PM, or 24 hours. Default: the one of `locale`. |
| `maxEvents` | `number` | How many events a day shows; past that, the last place says "+2 more". Default 3; `Infinity` shows them all. |
| `onEventClick` | `(event: Event) => void` | Called when an event is clicked, or pressed with Enter or Space. |
| `api` | `UseCalendarReturn<Event>` | The return of the component's hook (`useSelect`, `useDatePicker`…). The component then works on that state, and the app reads it and calls its actions anywhere on the page: give the options to the hook, not here. Give it from the first render on, or never. |
| `renderEvent` | `(event: CalendarEventView<Event>) => ReactNode` | Content of an event. Default: its name, and its time for an event of one day. |

Vue:

| Prop | Type | Description |
|---|---|---|
| `onUpdate:date` | `(date: IsoDate) => void` | The day the calendar goes to, for `v-model:date`. |
| `events` | `readonly Event[]` | The events. Each `value` once: it names the event. |
| `date` | `string` | The day the calendar is on: its month is shown. Set it together with the change handler to control it. Default: today. |
| `defaultDate` | `string` | The day at first, when `date` is not set. |
| `timeZone` | `string` | The time zone the calendar shows the events in, as `Asia/Tashkent`. Default: the browser's, once the calendar is on the page; UTC on the server and in the first render over its HTML. With server rendering, give it: the server and the browser then draw the same times. |
| `locale` | `string` | The language of the names of months and days, as for `Intl`. Default: the provider's, else `en-US`. |
| `startOfWeek` | `number` | The first day of a week: 0 for Sunday, 1 for Monday. Default: from `locale`. |
| `hourCycle` | `12 \| 24` | A 12-hour clock with AM and PM, or 24 hours. Default: the one of `locale`. |
| `maxEvents` | `number` | How many events a day shows; past that, the last place says "+2 more". Default 3; `Infinity` shows them all. |
| `onEventClick` | `(event: Event) => void` | Called when an event is clicked, or pressed with Enter or Space. |
| `api` | `UseCalendarReturn<Event> \| CalendarApi<Event, HTMLAttributes>` | The return of the component's hook (`useSelect`, `useDatePicker`…). The component then works on that state, and the app reads it and calls its actions anywhere on the page: give the options to the hook, not here. Give it from the start, or never. |
| `as` | `As` | Render another element or component instead, e.g. `:as="RouterLink"` or `:as="Button"`. Its root must be one DOM element. |

### CalendarRoot

React:

Holds the state. Renders a `<div>` with how the keys work for screen readers; without children, the header and the month.

| Prop | Type | Description |
|---|---|---|
| `onDateChange` | `(date: IsoDate) => void` | Called with the day the calendar goes to: the month before or after, today, or a day the keys went to. |
| `events` | `readonly Event[]` | The events. Each `value` once: it names the event. |
| `date` | `string` | The day the calendar is on: its month is shown. Set it together with the change handler to control it. Default: today. |
| `defaultDate` | `string` | The day at first, when `date` is not set. |
| `timeZone` | `string` | The time zone the calendar shows the events in, as `Asia/Tashkent`. Default: the browser's, once the calendar is on the page; UTC on the server and in the first render over its HTML. With server rendering, give it: the server and the browser then draw the same times. |
| `locale` | `string` | The language of the names of months and days, as for `Intl`. Default: the provider's, else `en-US`. |
| `startOfWeek` | `number` | The first day of a week: 0 for Sunday, 1 for Monday. Default: from `locale`. |
| `hourCycle` | `12 \| 24` | A 12-hour clock with AM and PM, or 24 hours. Default: the one of `locale`. |
| `maxEvents` | `number` | How many events a day shows; past that, the last place says "+2 more". Default 3; `Infinity` shows them all. |
| `onEventClick` | `(event: Event) => void` | Called when an event is clicked, or pressed with Enter or Space. |
| `api` | `UseCalendarReturn<Event>` | The return of the component's hook (`useSelect`, `useDatePicker`…). The component then works on that state, and the app reads it and calls its actions anywhere on the page: give the options to the hook, not here. Give it from the first render on, or never. |

Vue:

Holds the state. Renders a `<div>` with how the keys work for screen readers; without a slot, the header and the month.

| Prop | Type | Description |
|---|---|---|
| `onUpdate:date` | `(date: IsoDate) => void` | The day the calendar goes to, for `v-model:date`. |
| `events` | `readonly Event[]` | The events. Each `value` once: it names the event. |
| `date` | `string` | The day the calendar is on: its month is shown. Set it together with the change handler to control it. Default: today. |
| `defaultDate` | `string` | The day at first, when `date` is not set. |
| `timeZone` | `string` | The time zone the calendar shows the events in, as `Asia/Tashkent`. Default: the browser's, once the calendar is on the page; UTC on the server and in the first render over its HTML. With server rendering, give it: the server and the browser then draw the same times. |
| `locale` | `string` | The language of the names of months and days, as for `Intl`. Default: the provider's, else `en-US`. |
| `startOfWeek` | `number` | The first day of a week: 0 for Sunday, 1 for Monday. Default: from `locale`. |
| `hourCycle` | `12 \| 24` | A 12-hour clock with AM and PM, or 24 hours. Default: the one of `locale`. |
| `maxEvents` | `number` | How many events a day shows; past that, the last place says "+2 more". Default 3; `Infinity` shows them all. |
| `onEventClick` | `(event: Event) => void` | Called when an event is clicked, or pressed with Enter or Space. |
| `api` | `UseCalendarReturn<Event> \| CalendarApi<Event, HTMLAttributes>` | The return of the component's hook (`useSelect`, `useDatePicker`…). The component then works on that state, and the app reads it and calls its actions anywhere on the page: give the options to the hook, not here. Give it from the start, or never. |
| `as` | `As` | Render another element or component instead, e.g. `:as="RouterLink"` or `:as="Button"`. Its root must be one DOM element. |

### CalendarHeader

React:

The bar above the month. Without children: `CalendarTodayTrigger`, `CalendarPrevTrigger`, `CalendarNextTrigger` and `CalendarTitle`.

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### CalendarTitle

React:

The month shown, `January 2027`: it names the month for screen readers and says when it changes.

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### CalendarPrevTrigger

React:

The button to the month before. Named for screen readers; `‹` without children.

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### CalendarNextTrigger

React:

The button to the month after. Named for screen readers; `›` without children.

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### CalendarTodayTrigger

React:

The button to the month of today. Without children, the word of the texts: `Today`.

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### CalendarGrid

React:

The month: a grid of its weeks. Without children, the days of the week, then each week.

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### CalendarWeekday

React:

A day of the week in the head of the month: its short name, and its whole name for screen readers.

| Prop | Type | Description |
|---|---|---|
| `weekday` (required) | `CalendarWeekdayView` | The day of the week, one of `weekdays`. |
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### CalendarWeek

React:

One week: a row of the grid. Give it its `week`; without children, its days.

| Prop | Type | Description |
|---|---|---|
| `week` (required) | `CalendarWeekView<CalendarEventData<ItemValue>>` | The week, one of `weeks`. |
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### CalendarDay

React:

One day: a cell of the grid. Give it its `day`; without children, its number, which the arrow keys move to, the events drawn from it, and its "+2 more".

| Prop | Type | Description |
|---|---|---|
| `day` (required) | `CalendarDayView<CalendarEventData<ItemValue>>` | The day, one of the `days` of a week of `weeks`. |
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### CalendarDayNumber

React:

The number of a day in its cell: the button the arrow keys move to, named by its whole date. Give it its `day`.

| Prop | Type | Description |
|---|---|---|
| `day` (required) | `CalendarDayView<CalendarEventData<ItemValue>>` | The day, one of the `days` of a week of `weeks`. |
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### CalendarEvent

React:

One event on a week: a button, from its first day in the week across the days it covers. Give it its `event`; without children, its name and its time.

| Prop | Type | Description |
|---|---|---|
| `event` (required) | `CalendarEventView<CalendarEventData<ItemValue>>` | The event in its week, one of the `events` of a day of `weeks`. |
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### CalendarMore

React:

The button of a day whose events do not all fit: `+2 more` shows the whole week, then says `Show less`. Give it its `day`.

| Prop | Type | Description |
|---|---|---|
| `day` (required) | `CalendarDayView<CalendarEventData<ItemValue>>` | The day, one of the `days` of a week of `weeks`. |
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### useCalendar

React:

The calendar without components. Spread the attributes on your own elements.

| Returns | Type | Description |
|---|---|---|
| `date` (required) | `string` | The day the calendar is on. |
| `today` (required) | `string` | Today, in the calendar's time zone. |
| `timeZone` (required) | `string` | The time zone the events are shown in. |
| `title` (required) | `string` | The month shown: `January 2027`. |
| `weekdays` (required) | `CalendarWeekdayView[]` | The days of the week, in the order of the head of the month. |
| `weeks` (required) | `CalendarWeekView<Event>[]` | The weeks of the month shown, each with its days and their events. |
| `instructions` (required) | `string` | How the keys work in the calendar, for screen readers. |
| `setDate` (required) | `(date: IsoDate) => void` | Shows the month of a day. |
| `goToPrev` (required) | `() => void` | Shows the month before. |
| `goToNext` (required) | `() => void` | Shows the month after. |
| `goToToday` (required) | `() => void` | Shows the month of today. |
| `focus` (required) | `() => void` | Puts the focus on the day the keys move from. |
| `settle` (required) | `() => void` | Called by the adapter once the calendar is drawn: moves the focus where the keys took it. |
| `getRootProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your root element. |
| `getHeaderProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your header element. |
| `getTitleProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your title element. |
| `getPrevTriggerProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your prev-trigger element. |
| `getNextTriggerProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your next-trigger element. |
| `getTodayTriggerProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your today-trigger element. |
| `getGridProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your grid element. |
| `getHeadProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your head element. |
| `getWeekdayProps` (required) | `(weekday: CalendarWeekdayView) => HTMLAttributes<HTMLElement>` | Attributes for your weekday element. |
| `getWeekProps` (required) | `(props: WeekPartProps<Event>) => HTMLAttributes<HTMLElement>` | Attributes for your week element. |
| `getDayProps` (required) | `(props: DayPartProps<Event>) => HTMLAttributes<HTMLElement>` | Attributes for your day element. |
| `getDayNumberProps` (required) | `(props: DayPartProps<Event>) => HTMLAttributes<HTMLElement>` | Attributes for your day-number element. |
| `getEventProps` (required) | `(props: EventPartProps<Event>) => HTMLAttributes<HTMLElement>` | Attributes for your event element. |
| `getEventTimeProps` (required) | `(props: EventPartProps<Event>) => HTMLAttributes<HTMLElement>` | Attributes for your event-time element. |
| `getEventTitleProps` (required) | `(props: EventPartProps<Event>) => HTMLAttributes<HTMLElement>` | Attributes for your event-title element. |
| `getMoreProps` (required) | `(props: DayPartProps<Event>) => HTMLAttributes<HTMLElement>` | Attributes for your more element. |
| `moreText` (required) | `(day: CalendarDayView<Event>) => string` | The text of a day's "+2 more": `+2 more`, or `Show less` once its week is opened. |
| `getInstructionsProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your instructions element. |

Vue:

The calendar without components: bind the attributes to your own elements with `v-bind`.

| Returns | Type | Description |
|---|---|---|
| `date` (required) | `string` | The day the calendar is on. |
| `today` (required) | `string` | Today, in the calendar's time zone. |
| `timeZone` (required) | `string` | The time zone the events are shown in. |
| `title` (required) | `string` | The month shown: `January 2027`. |
| `weekdays` (required) | `CalendarWeekdayView[]` | The days of the week, in the order of the head of the month. |
| `weeks` (required) | `CalendarWeekView<Event>[]` | The weeks of the month shown, each with its days and their events. |
| `instructions` (required) | `string` | How the keys work in the calendar, for screen readers. |
| `setDate` (required) | `(date: IsoDate) => void` | Shows the month of a day. |
| `goToPrev` (required) | `() => void` | Shows the month before. |
| `goToNext` (required) | `() => void` | Shows the month after. |
| `goToToday` (required) | `() => void` | Shows the month of today. |
| `focus` (required) | `() => void` | Puts the focus on the day the keys move from. |
| `settle` (required) | `() => void` | Called by the adapter once the calendar is drawn: moves the focus where the keys took it. |
| `getRootProps` (required) | `() => HTMLAttributes` | Attributes for your root element. |
| `getHeaderProps` (required) | `() => HTMLAttributes` | Attributes for your header element. |
| `getTitleProps` (required) | `() => HTMLAttributes` | Attributes for your title element. |
| `getPrevTriggerProps` (required) | `() => HTMLAttributes` | Attributes for your prev-trigger element. |
| `getNextTriggerProps` (required) | `() => HTMLAttributes` | Attributes for your next-trigger element. |
| `getTodayTriggerProps` (required) | `() => HTMLAttributes` | Attributes for your today-trigger element. |
| `getGridProps` (required) | `() => HTMLAttributes` | Attributes for your grid element. |
| `getHeadProps` (required) | `() => HTMLAttributes` | Attributes for your head element. |
| `getWeekdayProps` (required) | `(weekday: CalendarWeekdayView) => HTMLAttributes` | Attributes for your weekday element. |
| `getWeekProps` (required) | `(props: CalendarWeekProps<Event>) => HTMLAttributes` | Attributes for your week element. |
| `getDayProps` (required) | `(props: CalendarDayProps<Event>) => HTMLAttributes` | Attributes for your day element. |
| `getDayNumberProps` (required) | `(props: CalendarDayProps<Event>) => HTMLAttributes` | Attributes for your day-number element. |
| `getEventProps` (required) | `(props: CalendarEventProps<Event>) => HTMLAttributes` | Attributes for your event element. |
| `getEventTimeProps` (required) | `(props: CalendarEventProps<Event>) => HTMLAttributes` | Attributes for your event-time element. |
| `getEventTitleProps` (required) | `(props: CalendarEventProps<Event>) => HTMLAttributes` | Attributes for your event-title element. |
| `getMoreProps` (required) | `(props: CalendarDayProps<Event>) => HTMLAttributes` | Attributes for your more element. |
| `moreText` (required) | `(day: CalendarDayView<Event>) => string` | The text of a day's "+2 more": `+2 more`, or `Show less` once its week is opened. |
| `getInstructionsProps` (required) | `() => HTMLAttributes` | Attributes for your instructions element. |
