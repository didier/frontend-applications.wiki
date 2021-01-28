# What did I change?

## ✍ — Refined copywriting

To more accurately show the user what is meant, I've changed some of the copy around to be more legible.

## 🗒 — New docs pages: [What is a framework?](./What-is-a-Framework)

## 📒 — Cleared up wiki and wiki sidebar

The wiki was quite messy. I've taken the time to add some new pages, clear up the sidebar into more defined sections and to separate the pages a bit more.

## 🧼 — Cleaning Data, Functional Programming

My documentation for cleaning data was a bit sub-par. I've updated it to explain the concepts better, so even less tech-savvy readers understand them.

## 📈 — Create new components for easy chart setup

I've created an `Axis` component which I can pass a position `<bottom, left>` and a scale. This is easily included into a chart component as such:

```svelte
<Axis
  {height}
  margin={CONFIG.MARGIN.LEFT}
  scale={yScale}
  position="left"
/>
```

If this is done for both the left and bottom (y and x) axes, you've got yourself a clear chart!

## Create new chart component that uses Svelte for building the chart, using D3 only as a calculation tool.

See https://github.com/didier/frontend-applications/blob/main/src/components/atoms/LineChart.svelte

## ⚙ — Refined data cleaning to make it less error prone

Sometimes, some properties would return undefined or `NaN`
. Using some type checking and the `Number.isNaN` function, I've been able to resolve these issues.

## ⚖ — Fully-responsive charts

I've added a way to auto-size and scale the charts based on the parent width and height. This is done using reactive assignment in Svelte.
