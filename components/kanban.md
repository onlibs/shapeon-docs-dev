# Kanban

A board of columns with cards: drag a card to its place, or a column along the board, or move them with the keys from their handles.

React:

```tsx
import { Kanban, type KanbanColumnValue } from '@shapeon/react/kanban'
import { useState } from 'react'

const stages = [
  { value: 'todo', label: 'To do' },
  { value: 'doing', label: 'Doing', limit: 2 },
  { value: 'done', label: 'Done' },
]
const work = [
  { value: 'call', label: 'Call the bank', column: 'todo' },
  { value: 'report', label: 'Write the report', column: 'todo' },
  { value: 'meet', label: 'Team meeting', column: 'doing' },
  { value: 'mail', label: 'Answer the mail', column: 'done' },
]

export function Sprint() {
  const [board, setBoard] = useState<KanbanColumnValue[]>()
  return (
    <>
      <Kanban label="Sprint" columns={stages} cards={work} value={board} onValueChange={setBoard} />
      <p>{board ? `${board[0]?.cards.length ?? 0} to do` : 'Not moved yet'}</p>
    </>
  )
}
```

Vue:

```vue
<script setup lang="ts">
import { Kanban, type KanbanColumnValue } from '@shapeon/vue/kanban'
import { ref } from 'vue'

const stages = [
  { value: 'todo', label: 'To do' },
  { value: 'doing', label: 'Doing', limit: 2 },
  { value: 'done', label: 'Done' },
]
const work = [
  { value: 'call', label: 'Call the bank', column: 'todo' },
  { value: 'report', label: 'Write the report', column: 'todo' },
  { value: 'meet', label: 'Team meeting', column: 'doing' },
  { value: 'mail', label: 'Answer the mail', column: 'done' },
]
const board = ref<KanbanColumnValue[]>()
</script>

<template>
  <Kanban v-model="board" label="Sprint" :columns="stages" :cards="work" />
  <p>{{ board ? `${board[0]?.cards.length ?? 0} to do` : 'Not moved yet' }}</p>
</template>
```

## When to use

Use `Kanban` when work moves through stages: tasks of a sprint, orders from new to delivered, candidates of a hiring. The column of a card is its state, and its place in the column is its priority. For one list put in order, use [SortableList](https://shapeon.onlibs.dev/components/sortable-list); for rows to sort and filter, use a [DataTable](https://shapeon.onlibs.dev/components/data-table).

## Examples

### Try the options

Lock the board and copy the code: only what differs from the defaults is written.

### The board is yours

`columns` are the columns, `cards` the cards; each card names its `column`. `value` (React) or `v-model` (Vue) is the board: the columns in order, each with the values of its cards in order, as `{ column, cards }`. The board does not change your data: while a card is dragged it only shows where the card would go, and once it is put down it calls `onValueChange` with the new board. The second argument has `columns`, the columns with their cards as items, and `move`:

- for a card, `type: 'card'`, its `value` and `item`, and the place it came `from` and went `to`, each as `{ column, index }` with the index from 0;
- for a column, `type: 'column'`, its `value` and `item`, and its places `from` and `to`.

Without a value the board keeps its own, from `defaultValue` or the order of `columns` and `cards`. Columns the value leaves out come after it; a card it does not place goes to the end of its own `column`; values that no column or card has are left out. So a card added to `cards` shows at the end of its column until it has a place.

### Dragging

A card is dragged by its handle, or by any part of it but its own controls; a column by its handle, or by its header. A mouse or a pen starts the drag once it moves a few pixels. A finger on a handle drags at once; a finger elsewhere holds still for a moment first, so the page still scrolls under it. A copy follows the pointer; the column a card would go to is marked with `data-over`. Escape puts it back.

Near an edge of the board, or of a column that scrolls its cards, they scroll on by themselves.

### Limits and rules

A column with `limit` takes no more cards from other columns once it holds that many: a drag and the keys pass over it, and `isFull` and `data-full` tell it. Its count shows "2 / 3".

`canMove` is asked for each place a card or a column could go to, with the same `move` as above. A place it refuses is passed over. `disabled` on a card keeps it in its place; on a column, it keeps its cards and takes none; on the board, it locks all.

### Saving a move

`onMove` is called once a move is shown. When it gives back a promise, the card or the column is marked with `data-pending` and cannot be moved again until the promise settles. If the promise fails, the board puts it back where it was, calls `onValueChange` with `move: null`, and says so aloud. A card goes back while it is still in the column the move put it in; a column, while it is still in the place the move put it in; otherwise the later move stays. Putting back does not look at `limit`: it shows what your app holds. So a board can show a move at once and save it in the background:

```ts
onMove: (move) => api.saveMove(move) // a failed request puts the card back
```

### Collapsed columns

The toggle in a column's header hides its cards. `collapsed` (React, with `onCollapsedChange`) or `v-model:collapsed` (Vue) are the values of the collapsed columns; `defaultCollapsed` the ones at first. A card dragged or moved to a collapsed column goes to its end.

### Your own markup

The parts are `KanbanRoot`, `KanbanLabel`, `KanbanContent`, `KanbanColumn`, `KanbanColumnHeader`, `KanbanColumnHandle`, `KanbanColumnTitle`, `KanbanColumnCount`, `KanbanColumnToggle`, `KanbanColumnContent`, `KanbanCard` and `KanbanCardHandle`. A column takes its `column` and a card its `card`; the other parts go inside them. `useKanban` gives their attributes for your own elements; then also render the root's parts for screen readers and the copy: `getInstructionsProps`, `getStatusProps` and `getOverlayProps`.

## Accessibility

| Key | Does |
|---|---|
| Space, Enter | On a handle: picks its card or column up, and puts it down. |
| ↓, ↑ | Moves the card held one place on or back in its column. |
| →, ← | Moves the card held to the next column, or the column held one place along; right to left with `dir="rtl"`. |
| Home, End | Moves it to the first or the last place. |
| Escape | Puts it back where it was. |
| Tab | Puts it back, and moves the focus on. |

Each column is a group named by its title, its cards a list. A handle is a button named after its card or column ("Move card Write the report", "Move column Done") that points at hidden instructions with `aria-describedby`. While something is held, a live region says where it is: picked up, each place it moves to, put down, put back, or sent back by the app, as "Doing, position 2 of 3". What is held by the keys moves itself and keeps the focus on its handle; the copy that follows a pointer is hidden from screen readers. The toggle of a column tells with `aria-expanded` whether its cards show. The words are in the texts of the provider, in English, Uzbek and Russian.

## Styling

| Part | Element | States |
|---|---|---|
| `kanban-root` | `<div>` | `data-dragging="pointer"` / `"keyboard"`, `data-disabled` |
| `kanban-label` | `<div>` | |
| `kanban-content` | `<div>` | |
| `kanban-column` | `<section>` | `data-value`, `data-dragging`, `data-over`, `data-full`, `data-collapsed`, `data-pending`, `data-disabled` |
| `kanban-column-header` | `<div>` | |
| `kanban-column-handle` | `<button>` | `data-disabled` |
| `kanban-column-title` | `<h3>` | |
| `kanban-column-count` | `<span>` | `data-full` |
| `kanban-column-toggle` | `<button>` | `aria-expanded` |
| `kanban-column-content` | `<ul>` | `hidden` while collapsed |
| `kanban-card` | `<li>` | `data-value`, `data-dragging`, `data-pending`, `data-disabled` |
| `kanban-card-handle` | `<button>` | `data-disabled` |
| `kanban-overlay` | `<div>` | the copy that follows the pointer, with `data-drag-copy` |

The kit sets the width of a column with `--shapeon-kanban-column` (18rem) and the most a column's cards take before they scroll with `--shapeon-kanban-height` (32rem). Cards and columns slide to their new places in 150 ms, and not at all for users who ask for less motion.

## API

### Kanban

A whole board in one element.

React:

| Prop | Type | Description |
|---|---|---|
| `onValueChange` | `(value: KanbanColumnValue[], details: KanbanChange<Column, Card>) => void` | Called with the new board; `details.move` tells what moved, `null` when a move is put back. |
| `onCollapsedChange` | `(collapsed: Column["value"][]) => void` | Called with the values of the collapsed columns. |
| `columns` (required) | `readonly Column[]` | The columns, in any order: `value` puts them in order. |
| `cards` (required) | `readonly Card[]` | The cards: each in the column `value` puts it in, or else in its own `column`. |
| `value` | `KanbanColumnValue[]` | The board: the columns in order, each with its cards in order, as values. |
| `defaultValue` | `KanbanColumnValue[]` | The board at first, when `value` is not set. Default: the columns and cards in their own order. |
| `disabled` | `boolean` | No card and no column can be moved. |
| `canMove` | `(move: KanbanMove<Column, Card>) => boolean` | Whether a card or a column may go to a place; a place it may not go to is passed over. |
| `onMove` | `(move: KanbanMove<Column, Card>) => unknown` | Called once a move is shown. A promise it gives back that fails puts the card or the column back where it was, and says so; until it settles, the card or the column cannot be moved. |
| `collapsed` | `Column["value"][]` | The columns whose cards are hidden, by value. |
| `defaultCollapsed` | `Column["value"][]` | The columns whose cards are hidden at first, when `collapsed` is not set. |
| `api` | `UseKanbanReturn<Column, Card>` | The return of the component's hook (`useSelect`, `useDatePicker`…). The component then works on that state, and the app reads it and calls its actions anywhere on the page: give the options to the hook, not here. Give it from the first render on, or never. |
| `label` | `ReactNode` | The name of the board, shown above it. |
| `renderCard` | `(card: Card) => ReactNode` | Content of a card, after its handle. Default: its text. |

Vue:

| Prop | Type | Description |
|---|---|---|
| `modelValue` | `readonly KanbanColumnValue[]` | The board, for `v-model`. |
| `onUpdate:modelValue` | `(value: KanbanColumnValue[], details: KanbanChange<Column, Card>) => void` | The second argument tells what moved, or `move: null` when a move is put back. |
| `onUpdate:collapsed` | `(collapsed: Column["value"][]) => void` | The collapsed columns, for `v-model:collapsed`. |
| `defaultValue` | `KanbanColumnValue[]` | The board at first, when `value` is not set. Default: the columns and cards in their own order. |
| `disabled` | `boolean` | No card and no column can be moved. |
| `columns` (required) | `readonly Column[]` | The columns, in any order: `value` puts them in order. |
| `cards` (required) | `readonly Card[]` | The cards: each in the column `value` puts it in, or else in its own `column`. |
| `canMove` | `(move: KanbanMove<Column, Card>) => boolean` | Whether a card or a column may go to a place; a place it may not go to is passed over. |
| `onMove` | `(move: KanbanMove<Column, Card>) => unknown` | Called once a move is shown. A promise it gives back that fails puts the card or the column back where it was, and says so; until it settles, the card or the column cannot be moved. |
| `collapsed` | `Column["value"][]` | The columns whose cards are hidden, by value. |
| `defaultCollapsed` | `Column["value"][]` | The columns whose cards are hidden at first, when `collapsed` is not set. |
| `api` | `UseKanbanReturn<Column, Card> \| KanbanApi<Column, Card, HTMLAttributes>` | The return of the component's hook (`useSelect`, `useDatePicker`…). The component then works on that state, and the app reads it and calls its actions anywhere on the page: give the options to the hook, not here. Give it from the start, or never. |
| `as` | `As` | Render another element or component instead, e.g. `:as="RouterLink"` or `:as="Button"`. Its root must be one DOM element. |
| `label` | `string` | The name of the board, shown above it. Or the `label` slot. |

### KanbanRoot

React:

Holds the state. Renders a `<div>` with what a screen reader is told and the place where the dragged copy goes; without children, the board itself.

| Prop | Type | Description |
|---|---|---|
| `onValueChange` | `(value: KanbanColumnValue[], details: KanbanChange<Column, Card>) => void` | Called with the new board; `details.move` tells what moved, `null` when a move is put back. |
| `onCollapsedChange` | `(collapsed: Column["value"][]) => void` | Called with the values of the collapsed columns. |
| `columns` (required) | `readonly Column[]` | The columns, in any order: `value` puts them in order. |
| `cards` (required) | `readonly Card[]` | The cards: each in the column `value` puts it in, or else in its own `column`. |
| `value` | `KanbanColumnValue[]` | The board: the columns in order, each with its cards in order, as values. |
| `defaultValue` | `KanbanColumnValue[]` | The board at first, when `value` is not set. Default: the columns and cards in their own order. |
| `disabled` | `boolean` | No card and no column can be moved. |
| `canMove` | `(move: KanbanMove<Column, Card>) => boolean` | Whether a card or a column may go to a place; a place it may not go to is passed over. |
| `onMove` | `(move: KanbanMove<Column, Card>) => unknown` | Called once a move is shown. A promise it gives back that fails puts the card or the column back where it was, and says so; until it settles, the card or the column cannot be moved. |
| `collapsed` | `Column["value"][]` | The columns whose cards are hidden, by value. |
| `defaultCollapsed` | `Column["value"][]` | The columns whose cards are hidden at first, when `collapsed` is not set. |
| `api` | `UseKanbanReturn<Column, Card>` | The return of the component's hook (`useSelect`, `useDatePicker`…). The component then works on that state, and the app reads it and calls its actions anywhere on the page: give the options to the hook, not here. Give it from the first render on, or never. |

Vue:

Holds the state. Renders a `<div>` with what a screen reader is told and the place where the dragged copy goes; without a slot, the board itself.

| Prop | Type | Description |
|---|---|---|
| `modelValue` | `readonly KanbanColumnValue[]` | The board, for `v-model`. |
| `onUpdate:modelValue` | `(value: KanbanColumnValue[], details: KanbanChange<Column, Card>) => void` | The second argument tells what moved, or `move: null` when a move is put back. |
| `onUpdate:collapsed` | `(collapsed: Column["value"][]) => void` | The collapsed columns, for `v-model:collapsed`. |
| `defaultValue` | `KanbanColumnValue[]` | The board at first, when `value` is not set. Default: the columns and cards in their own order. |
| `disabled` | `boolean` | No card and no column can be moved. |
| `columns` (required) | `readonly Column[]` | The columns, in any order: `value` puts them in order. |
| `cards` (required) | `readonly Card[]` | The cards: each in the column `value` puts it in, or else in its own `column`. |
| `canMove` | `(move: KanbanMove<Column, Card>) => boolean` | Whether a card or a column may go to a place; a place it may not go to is passed over. |
| `onMove` | `(move: KanbanMove<Column, Card>) => unknown` | Called once a move is shown. A promise it gives back that fails puts the card or the column back where it was, and says so; until it settles, the card or the column cannot be moved. |
| `collapsed` | `Column["value"][]` | The columns whose cards are hidden, by value. |
| `defaultCollapsed` | `Column["value"][]` | The columns whose cards are hidden at first, when `collapsed` is not set. |
| `api` | `UseKanbanReturn<Column, Card> \| KanbanApi<Column, Card, HTMLAttributes>` | The return of the component's hook (`useSelect`, `useDatePicker`…). The component then works on that state, and the app reads it and calls its actions anywhere on the page: give the options to the hook, not here. Give it from the start, or never. |
| `as` | `As` | Render another element or component instead, e.g. `:as="RouterLink"` or `:as="Button"`. Its root must be one DOM element. |

### KanbanLabel

React:

The name of the board.

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### KanbanContent

React:

The columns: a `<div>`. Without children, each column with its header and its cards.

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### KanbanColumn

React:

One column: a `<section>`. Give it its `column`.

| Prop | Type | Description |
|---|---|---|
| `column` (required) | `KanbanColumnData<ItemValue>` | The column it stands for, one of `columns`. |
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### KanbanColumnHeader

React:

The top of a column: the column is dragged from it, but from its own controls.

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### KanbanColumnTitle

React:

The name of a column: an `<h3>`, which names the column.

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### KanbanColumnCount

React:

How many cards a column has, and its limit. Without children, "3" or "3 / 5".

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### KanbanColumnHandle

React:

The button that moves its column: dragged at once, or with the keys.

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### KanbanColumnToggle

React:

The button that hides or shows the cards of its column.

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### KanbanColumnContent

React:

The cards of a column: a `<ul>`, hidden while the column is collapsed.

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### KanbanCard

React:

One card: an `<li>`, dragged from anywhere on it but its own controls. Give it its `card`.

| Prop | Type | Description |
|---|---|---|
| `card` (required) | `KanbanCardData<ItemValue>` | The card it stands for, one of `cards`. |
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### KanbanCardHandle

React:

The button that moves its card: dragged at once, or with the keys. Put it in a card.

| Prop | Type | Description |
|---|---|---|
| `as` (required) | `Tag \| (undefined & Tag)` | Render another element or component instead, e.g. `as={Link}` or `as={Button}`. It must pass its props and ref on to a DOM element. |

Vue:

Not in Vue.

### useKanban

React:

The board without components. Spread the attributes on your own elements.

| Returns | Type | Description |
|---|---|---|
| `columns` (required) | `KanbanColumnView<Column, Card>[]` | The columns with their cards as they are shown: in a drag, with the dragged one where it would go. |
| `value` (required) | `KanbanColumnValue[]` | The board now, as values. |
| `dragging` (required) | `KanbanDragging<Column, Card> \| null` | The card or the column being dragged, or `null`. |
| `collapsed` (required) | `Column["value"][]` | The values of the collapsed columns. |
| `instructions` (required) | `string` | The words of the instructions part: how to move a card or a column with the keys. |
| `announcement` (required) | `string` | The words of the status part: what the board last said. |
| `isCollapsed` (required) | `(column: Column) => boolean` | Whether a column's cards are hidden. |
| `isFull` (required) | `(column: Column) => boolean` | Whether a column has as many cards as its `limit`. |
| `countOf` (required) | `(column: Column) => string` | The count of a column's cards, with its limit when it has one: "3" or "3 / 5". |
| `setValue` (required) | `(value: KanbanColumnValue[]) => void` | Puts the board in an order, from outside. |
| `setCollapsed` (required) | `(column: Column, collapsed: boolean) => void` | Hides or shows a column's cards. |
| `settle` (required) | `() => void` | For the adapter, after the board is drawn: slides things into place and keeps the focus. |
| `getRootProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your root element. |
| `getLabelProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your label element. |
| `getContentProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your content element. |
| `getColumnProps` (required) | `(props: ColumnPartProps<Column>) => HTMLAttributes<HTMLElement>` | Attributes for your column element. |
| `getColumnHeaderProps` (required) | `(props: ColumnPartProps<Column>) => HTMLAttributes<HTMLElement>` | Attributes for your column-header element. |
| `getColumnTitleProps` (required) | `(props: ColumnPartProps<Column>) => HTMLAttributes<HTMLElement>` | Attributes for your column-title element. |
| `getColumnCountProps` (required) | `(props: ColumnPartProps<Column>) => HTMLAttributes<HTMLElement>` | How many cards a column has, and its limit: "3" or "3 / 5". |
| `getColumnHandleProps` (required) | `(props: ColumnPartProps<Column>) => HTMLAttributes<HTMLElement>` | Attributes for your column-handle element. |
| `getColumnToggleProps` (required) | `(props: ColumnPartProps<Column>) => HTMLAttributes<HTMLElement>` | Attributes for your column-toggle element. |
| `getColumnContentProps` (required) | `(props: ColumnPartProps<Column>) => HTMLAttributes<HTMLElement>` | Attributes for your column-content element. |
| `getCardProps` (required) | `(props: CardPartProps<Card>) => HTMLAttributes<HTMLElement>` | Attributes for your card element. |
| `getCardHandleProps` (required) | `(props: CardPartProps<Card>) => HTMLAttributes<HTMLElement>` | Attributes for your card-handle element. |
| `getInstructionsProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your instructions element. |
| `getStatusProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your status element. |
| `getOverlayProps` (required) | `() => HTMLAttributes<HTMLElement>` | Attributes for your overlay element. |

Vue:

The board without components: bind the attributes to your own elements with `v-bind`.

| Returns | Type | Description |
|---|---|---|
| `columns` (required) | `KanbanColumnView<Column, Card>[]` | The columns with their cards as they are shown: in a drag, with the dragged one where it would go. |
| `value` (required) | `KanbanColumnValue[]` | The board now, as values. |
| `dragging` (required) | `KanbanDragging<Column, Card> \| null` | The card or the column being dragged, or `null`. |
| `collapsed` (required) | `Column["value"][]` | The values of the collapsed columns. |
| `instructions` (required) | `string` | The words of the instructions part: how to move a card or a column with the keys. |
| `announcement` (required) | `string` | The words of the status part: what the board last said. |
| `isCollapsed` (required) | `(column: Column) => boolean` | Whether a column's cards are hidden. |
| `isFull` (required) | `(column: Column) => boolean` | Whether a column has as many cards as its `limit`. |
| `countOf` (required) | `(column: Column) => string` | The count of a column's cards, with its limit when it has one: "3" or "3 / 5". |
| `setValue` (required) | `(value: KanbanColumnValue[]) => void` | Puts the board in an order, from outside. |
| `setCollapsed` (required) | `(column: Column, collapsed: boolean) => void` | Hides or shows a column's cards. |
| `settle` (required) | `() => void` | For the adapter, after the board is drawn: slides things into place and keeps the focus. |
| `getRootProps` (required) | `() => HTMLAttributes` | Attributes for your root element. |
| `getLabelProps` (required) | `() => HTMLAttributes` | Attributes for your label element. |
| `getContentProps` (required) | `() => HTMLAttributes` | Attributes for your content element. |
| `getColumnProps` (required) | `(props: KanbanColumnProps<Column>) => HTMLAttributes` | Attributes for your column element. |
| `getColumnHeaderProps` (required) | `(props: KanbanColumnProps<Column>) => HTMLAttributes` | Attributes for your column-header element. |
| `getColumnTitleProps` (required) | `(props: KanbanColumnProps<Column>) => HTMLAttributes` | Attributes for your column-title element. |
| `getColumnCountProps` (required) | `(props: KanbanColumnProps<Column>) => HTMLAttributes` | How many cards a column has, and its limit: "3" or "3 / 5". |
| `getColumnHandleProps` (required) | `(props: KanbanColumnProps<Column>) => HTMLAttributes` | Attributes for your column-handle element. |
| `getColumnToggleProps` (required) | `(props: KanbanColumnProps<Column>) => HTMLAttributes` | Attributes for your column-toggle element. |
| `getColumnContentProps` (required) | `(props: KanbanColumnProps<Column>) => HTMLAttributes` | Attributes for your column-content element. |
| `getCardProps` (required) | `(props: KanbanCardProps<Card>) => HTMLAttributes` | Attributes for your card element. |
| `getCardHandleProps` (required) | `(props: KanbanCardProps<Card>) => HTMLAttributes` | Attributes for your card-handle element. |
| `getInstructionsProps` (required) | `() => HTMLAttributes` | Attributes for your instructions element. |
| `getStatusProps` (required) | `() => HTMLAttributes` | Attributes for your status element. |
| `getOverlayProps` (required) | `() => HTMLAttributes` | Attributes for your overlay element. |
