---
documentationVersion: 1
visuallyjsVersion: 2
ready: true
---

# Neighbourhood Views in Svelte

Explore a classification of organic compounds through a main diagram and four synchronised, interactive views showing the selected node’s predecessors, successors, neighbours and siblings. The same approach can be applied to a wide range of dataset browsing scenarios, including organisational hierarchies, product catalogues, dependency graphs and knowledge graphs.

> **For coding agents.** This guide explains how the starter works and where to make changes. If you already have it running, jump to [Architecture](#architecture).

## Architecture

The main surface and four neighbourhoods share a focus id. Each popup renders its own subset of the hierarchy. Keeping panel visibility separate from focus lets a user hide a view without discarding the selection.

App holds `focusNodeId` and `popupVisibility` in local state. Each `$derived.by` block builds the data for a [Popup](src/Popup.svelte) from the same initial graph and current focus.

## Project structure

- [App](src/App.svelte) composes the views and binds their inputs.
- [data-adapter.js](src/data-adapter.js) — parse turns nested chemical categories into nodes and links.
- [Global styles](src/index.css) provide the entry point for the layout and theme.

## Initialisation

[main.js](src/main.js) imports the stylesheet and mounts `App` on the `root` element in [index.html](index.html). [Vite](vite.config.js) compiles Svelte components with the Svelte plugin. App parses the bundled hierarchy before the first render.

## Data model

The [sample hierarchy](src/assets/dataset.js) uses keyed children. This excerpt omits the nested children for clarity.

```js
{ id: "organic-compound", label: "Organic compound" }
```

[data-adapter.js](src/data-adapter.js) turns the keyed hierarchy into nodes and edges. The first node supplies the initial focus. The successor traversal uses a stack and a visited set to follow outgoing links without adding the same node twice.

## Rendering

Computed datasets derive successors, predecessors, neighbours and siblings from the current focus. [Popup](src/Popup.svelte) renders each neighbourhood.

## User interactions

Select a node. `handleNodeTap` records the id, centres the main diagram and updates its selection. Compare Successors with Predecessors. The former traverses descendants, while the latter filters links that end at the focus. Hide All and Show All change panel visibility independently.

## Custom functionality

`popupVisibility` controls the panels independently of the selected node. Compare Hide All with Show All.

## Extending the application

Edit the Organic compound label in [dataset.js](src/assets/dataset.js) and retain its id. Reload, focus a child and check that its predecessor has the new label. Refocus the root to check its descendants.

## Related documentation

See [Building a rich content app](https://visuallyjs.com/docs/apps/building-an-app?lib=svelte) for component setup and [Adding interactivity](https://visuallyjs.com/docs/apps/adding-interactivity?lib=svelte) for event handling.
