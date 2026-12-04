# exocortex-miniapp

Static page for a Telegram Mini App of the Exocortex assistant bot, served by GitHub Pages.

The repository holds no data: anything the page shows arrives in the URL fragment (`#…`) set by the bot, and taps go back to the bot through `Telegram.WebApp.sendData`. No server, no tokens, no personal content.

`index.html` is currently a probe: it checks that `sendData` reaches the bot and measures how much of the URL fragment survives Telegram's own launch parameters.
