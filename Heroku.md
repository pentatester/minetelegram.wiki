Here's step by step process to deploy [minetelegram](https://github.com/hexatester/minetelegram)  to [heroku](https://heroku.com/).

Deployment

1. Register / Login to heroku.

2. Then press the [![Deploy to heroku](https://www.herokucdn.com/deploy/button.png)](https://heroku.com/deploy?template=https://github.com/hexatester/minetelegram) button.

3. Set app name & choose a region if you want.

4. Then set config vars as folowing
   A var with key `HEROKU` set the value to `YES`.
   A var with key `TOKEN` set the value to your telegram bot token, [Get here](https://t.me/botFather).
   A var with key `USER` set the value to your telegram user id, [Get here](https://t.me/myidbot).
   More on [How to set heroku config vars](https://devcenter.heroku.com/articles/config-vars)

5. After app deployed, then go to manage app.

6. Go to `Resource` tab.

7. Disable web dyno, enable worker dyno.
   Click pencil / edit button of `web npm start` then set tick off (disable), confirm.
   Click pencil / edit button of `worker node heroku.js` then set tick on (enable), confirm.

8. Finally, restart the dynos.
   Click `More` button (top right corner), then `Restart all dynos`, comfirm.

To install latest [minetelegram](https://github.com/hexatester/minetelegram) update just repeat the same deployment process.