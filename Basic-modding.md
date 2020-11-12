# Basic Modding

### General notes

**Be sure and use a text editor (such as Notepad, Notepad++, etc.) and NOT a word processor (such as WordPad.)**

Most of these files are in the [JSON format](https://www.json.org/json-en.html) and are "minified" by default (all whitespace is collapsed down.) This makes it hard to find and edit the particular value that you are looking for. It is helpful if you are using a text editor that will let you reformat JSON.

* If you're using Notepad++ (Windows only) install the [JSTool plugin](https://stackoverflow.com/a/5083037/947870).
* if you're using Sublime Text (available for all platforms) use the [Pretty JSON plugin](https://blog.adriaan.io/sublime-pretty-json.html).
* If you're on Linux and using `vim`, here is a [neat trick](https://coderwall.com/p/faceag/format-json-in-vim) for quickly formatting JSON without leaving `vim`. Type `:%!python -m json.tool`

### Giving yourself lots of (thing)

Edit `data/user/userItemList.json`, this file contains your inventory of various types of items (stones, CC, tickets, etc.) For each of the things below, you will find a keyword. Do a search for that keyword, and you should see a block that looks like this:
```json
  {
    "userId": "462a929a-a07a-11e9-9dcc-02ad385f3baa",
    "itemId": "PRESENTED_MONEY",
    "environmentId": "COMMON",
    "quantity": 987500,
    "total": 0,
    "item": {
      "itemCode": "PRESENTED_MONEY",
      "name": "Magia Stone",
      "shortDescription": "In-Game Currency",
      "description": "In-Game Currency",
      "canUse": false,
      "isSellable": false,
      "itemType": "MONEY",
      "treasureChestColor": "GOLD",
      "price": 0,
      "sortKey": 0
    },
    "createdAt": "2019/07/07 00:34:04"
  },
```

Change the value of `quantity` to the amount of whatever thing it is that you want.

**You will need to restart the Magia Record client in order for the new value to take effect.**

* Stones: `MONEY` (paid) and/or `PRESENTED_MONEY` (free)
* Magia Chips: `PRISM`
* Support Points: `YELL`
* Solo Ticket: `GACHA_TICKET`
* 10 Pull Ticket: `GACHA10_TICKET`
* Daily Coins: `DAILY_COIN`
* Mirrors Coins: `ARENA_COIN`

### Resetting pity count

Edit `data/user/userGachaGroupList.json`, change all values of `count` to whatever you want the pity counter to be. No need to kill the app or restart the server, just exit the gacha screen and go back in and the pity count change should take effect.
