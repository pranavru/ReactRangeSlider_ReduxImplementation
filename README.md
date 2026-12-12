# React Range Slider — Redux Implementation

A 2020 Create React App implementation of a date-range filter slider wired to Redux. The `master` branch was last updated in 2020 and the project is not actively maintained; dependencies are correspondingly dated (see Maintenance status).

## Purpose

The component lets a user select a date range on a slider with an accompanying bar chart, and stores the selected range in Redux so other parts of an application (for example a map filter) can react to it.

## Implemented functionality

- `src/RangeFilter/RangeSlider.js` — class component built on `react-compound-slider` (`Slider`, `Rail`, `Handles`, `Tracks`, `Ticks`). It renders a loading state while data loads, a bar chart (`BarChart`) behind the rail, custom handles/tracks/ticks, and formatted date labels using `date-fns` and a `d3-scale` time scale.
- On mount it calls `fetchMapFilter()`; on slide end it dispatches the selected values through `editMapFilter(values, domain, data)`.
- `src/RangeFilter/` also contains `BarChart.js`, `Handle.js`, `KeyboardHandle.js`, `Tick.js`, and `Track.js`.
- `src/redux/` contains the store wiring (`configureStore.js`, `ActionCreators.js`, `ActionTypes.js`, `mapFilter.js`, `dataVuzix.js`).
- `src/MainComponent.js`, `src/App.js`, and `src/index.js` assemble the demo application. `src/App.test.js` is the Create React App smoke test; there is no broader test suite in this repository.

## Component interface (as implemented)

`RangeSlider` is connected with `connect(mapStateToProps, mapDispatchToProps)` and expects:

- `DataVuzix` — data object whose `isLoading` flag controls the loading state
- `MapFilter.mapFilter.mapDateRange` — object with `values`, `domain`, `data`, and `updated`
- `fetchMapFilter` — action creator called on mount
- `editMapFilter(values, domain, data)` — action creator called when sliding ends

This is an application component, not a published reusable package: it is not published to npm and its props are coupled to this app's Redux state shape.

## Stack

- React 16 and Redux (`react-redux`, `redux-thunk`, `redux-logger`)
- Create React App (`react-scripts` 3.4.1)
- `react-compound-slider`, `d3-scale`, `date-fns`, `reactstrap`/Bootstrap

## Running locally

The scripts in `package.json` are the standard Create React App scripts:

```bash
npm install
npm start
```

`npm test` runs the CRA test runner and `npm run build` produces a production build. Because the toolchain is from 2020, installation and builds on current Node.js versions are not guaranteed and have not been verified here.

## Architectural notes

Filter state lives in Redux rather than in the slider component: the slider is a controlled view over `mapDateRange`, dispatching edits on slide end. The bar chart and slider share the same time scale so the distribution and the selection stay aligned.

## Maintenance status

Historical project; `master` was last updated in 2020. There are open Dependabot pull requests proposing dependency updates that have not been merged. No production deployment is claimed.
