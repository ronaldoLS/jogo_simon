# Simon Memory Game

A browser game built with HTML, CSS and JavaScript. Memorise a sequence of coloured lights and sounds, then repeat it as the sequence grows.

[Play in your browser](https://ronaldols.github.io/jogo_simon/)

## How to play

Press the power icon, watch the sequence and click the colours in the same order. Each successful round adds a new step. A wrong input ends the run. The interface shows the score and stores the best score in a browser cookie.

## Implementation

- [App.js](js/App.js) generates the random sequence, gates player input during playback, validates each input and updates the score.
- [Botao.mjs](js/Botao.mjs) encapsulates the buttons’ light and sound feedback.

This is an early JavaScript learning project focused on DOM events, timing and game state.

## Run locally

Serve the repository root with a local static HTTP server, then open the server URL in a modern browser. No framework or package installation is required. Serving the files over HTTP allows the browser to load the JavaScript modules.

## Credits

The bundled [Font Awesome notice](fontawesome-free-6.4.0-web/LICENSE.txt) covers the icons. The repository notes point to Freesound for audio.
