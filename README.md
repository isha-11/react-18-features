# React 18 features

One click updates three pieces of state inside a `setTimeout`. The old way, React renders three times. In React 18, it renders once.

[![The batching demo after one click on each side. The React 17 side logged three more renders, the React 18 side logged one.](docs/batching.png)](https://isha-11.github.io/react-18-features/)

I built this in 2022 to see what React 18 changed, with the old and new behaviour side by side. **[Open the demo](https://isha-11.github.io/react-18-features/)**.

## What you can try

- **Automatic batching:** update state from a click, a `setTimeout` or `flushSync`, and count the renders.
- **`useTransition` and `useDeferredValue`:** type while 5,000 rows render. With React 18, the text box updates first and the list follows.
- **Suspense with a transition:** search for a country and keep the old results on screen while the new ones load. The countries API it used has since shut down, so this one no longer loads.

## How it works

Each side is its own app in an iframe. Both run React 18.1. The left one starts with the old `ReactDOM.render`, which makes React behave like version 17. The right one uses `createRoot`, which turns the new features on.

## Stack

React 18.1, TypeScript, Vite, styled-components, React Router

## Run it

```bash
npm install
npm start
```

## Licence

Zero BSD © Isha Pachkawade
