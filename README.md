<p align="center"><picture>
  <source media="(max-width: 600px)" srcset="docs/header-phone.svg">
  <img src="docs/header.svg" width="960" alt="Content Filtration System. Words pass through a filter one by one, and the bad one is stopped and covered.">
</picture></p>

I'm not working on this anymore. The code is here as we left it.

# Content Filtration System

A small React app that checks a piece of text for profanity. You type something, press Check Content, and it answers yes or no. It was our team project for Smart India Hackathon 2024.

The check is the word list in the [bad-words](https://www.npmjs.com/package/bad-words) package, so it catches listed English words and nothing about meaning or context.

## Run it

```bash
git clone https://github.com/desmonub/Content-Filtration-System.git
cd Content-Filtration-System
npm ci
npm start
```

`npm test` runs one test, which checks that the page renders. `npm run build` makes a production build. The app runs entirely in the browser.

## Changing what it flags

The filter is created in [src/App.js](src/App.js). bad-words has `addWords` and `removeWords` for adjusting the list.
