Installation :

`npm install minetelegram --save`

Example :

```js
const { createMinetelegram } = require('minetelegram')

const minetelegramOptions = {
  token: TOKEN,
  user: USER,
  echo: true,
  filters: [], // default filters for bot
  commands: {}, // default commands? not recomended
  plugins: [], // list of mineflayer your plugins
  chat: true, // send minecraft chat to telegram
  whisper: true, // send minecraft whisper to telegram
  message: false // send all minecraft message to telegram, enabling this will overide chat & whisper to false
}

const minetelegram = createMinetelegram(minetelegramOptions)

// add your default commands here !!!
// minetelegram.addCommand('hi', function, 'test')

// add plugin to use in each instance of bot
function somePlugin (bot) {
  function someFunction() {
    bot.chat('Yay!');
  }
  bot.someFunction = someFunction;
minetelegram.addPlugin(somePlugin)

// to create a bot instance
const bot = minetelegram.createBot({
  host: 'localhost', // optional
  port: 25565, // optional
  username: 'email@example.com', // email and password are required only for
  password: '12345678', // online-mode=true servers
  version: false // false corresponds to auto version detection (that's the default), put for example "1.8.8" if you need a specific version
})

// add your code for specific bot here before minetelegram.launch()

minetelegram.launch()
```