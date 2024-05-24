# Templates

Even after parsing the `.sav` file into `.json`, you might still find it hard to find values, or the length of the json file is just too long. To fix that problem you can use templates to filter specific things that you want to see.

Here's an example of the parsed file before and after using template.

Before:

![image](https://github.com/Galactic647/Tyrano-Save-Reader/assets/44773161/846bcc54-6db6-4efa-9d6e-5419c3da9efa)

After:

![image](https://github.com/Galactic647/Tyrano-Save-Reader/assets/44773161/b9570488-9abd-4400-a4a9-fc7f96ce220c)

As you can see, it looks a lot more readable after using a template. Not just that, but the size of the `.json` file is also different. Before using template the `.json` file is around 4.5 million lines long, while after using a template it reduce it to just 25. I would say that's quite significant.

But of course the above case is one of the extreme cases but generally using a template will reduce the size by quite a lot, specifically if you only target specific slots.

-------------------

# How to make templates

Creating a template itself will take a while, and you will be reading quite a bit between the game and the reference `parsed.json`, but the result is always satisfying.

-------------------

## Understanding the structure

The template will be in `json` format, it have several entries.

* `game`  
  The name of the game
* `game-executable`  
  The filename of the executable including the extension, this is required for automatic template detection.
* `save-tabs` (Optional)  
  The number of save tabs the game have. Here's an example of one  
  ![image](https://github.com/Galactic647/Tyrano-Save-Reader/assets/44773161/e15718c5-fbe3-41c2-b0bd-ca22e647a87c)  
  In this game, there are 10 save tabs.
* `save-slots-per-tab` (Optional)  
  The number of save slots per tab. Here's an example of one  
  ![image](https://github.com/Galactic647/Tyrano-Save-Reader/assets/44773161/8ec19440-88ba-43b3-83ed-1ad5650d3112)  
  In this game, there are 10 save slots per tab.
* `parsed-slot-style` (Optional)  
  This is the style format which the program will try to follow when parsing each slot. There are a specific values you can use.  
  * `{tab}`  
    The parameter that will show what tab each slot is from.
  * `{tab_slot}`  
    The parameter that will show what order/index the slot is respective on the tab.
  * `{slot}`  
    The parameter that will show the true order/index of the slot. (0 based index).

  Here's an example of using style. Let's say we want the parsed style to parse each slot to look like this.

  ```json
  {
    "Save 1-1": {...},
    "Save 1-2": {...},
    ...
  }
  ```

  Then we can just write the style as

  ```json
  "parsed-slot-style": "Save {tab}-{tab_slot}"
  ```

  As long as you set the parameters (the one with curly braces) correctly, then you can style it however you want. If leave empty, it will use

  ```json
  "parsed-slot-style": "{slot}"
  ```

  by default.
* `slots-to-check` (Optional)  
  This is a list of which slots to display on the parsed file, it's useful if you want to parse only one or more specific slots.
  
  **Note: It has to follow the same style as `parsed-slot-style`**  
  For example, if you use the style

  ```json
  "parsed-slot-style": "Save {tab}-{tab_slot}"
  ```

  Then you have to set `slots-to-check` value to

  ```json
  "slots-to-check": ["Save 1-1", "Save 2-3"]
  ```

  If `parsed-slot-style` is empty, then you can specify the index of the slots you want to use, and it has to be a 0 based index.

  ```json
  "slots-to-check": ["0", "12"]
  ```

* `variables`  
  This is the most important one, this one is the one you will work on the most, what you write here is what will be displayed on the parsed file.  
  It uses key value pairs, where the key is the name of the variables you want to use and the value is the path to that value.

-------------------

## Making the template

* First of all you need to open the game and make sure to save on the first slot, like this
  ![image](https://github.com/Galactic647/Tyrano-Save-Reader/assets/44773161/c5dc6d31-9ce1-497a-8d4e-805e0b1d7367)

* Next you need to get a `reference` to start making the template. You can do this by simply running  

  ```
  convert -i "path/to/your_game/save.sav" -f
  ```

  This will parse the first slot you just saved onto `parsed.json`.

* Open `parsed.json` on a text editor.

* Create a new file and name it `whatever you want.json`.

* Now you need to write the entries for your game template like below and fill it with the necessary details.

  ```json
    {
        "game": "Your Game Name",
        "game-executable": "Your Game Executable.exe",
        "save-tabs": -1,
        "save-slots-per-tab": -1,
        "parsed-slot-style": "",
        "slots-to-check": [],
        "variables": {}
    }
  ```

  Make sure to follow the instruction correctly for `parsed-slot-style` and `slots-to-check` or just empty them out like shown above to not use them.

  You can set `save-tabs` and `save-slots-per-tab` to `-1` if you don't want to use them, or just delete the line.

* Last one is filling out the `variables`.

  First you need to find out the value you want to use, for example, right here we want to get the `intimacy` value.

  ![image](https://github.com/Galactic647/Tyrano-Save-Reader/assets/44773161/14063e9b-7dfc-47df-8d94-7acc832aedf4)  
  
  Then you need to search where is that value located in `parsed.json`. Let's say we found it and it's located here

  ![image](https://github.com/Galactic647/Tyrano-Save-Reader/assets/44773161/8f7b81ad-a8ad-47c3-b2a7-bff0fdb14ff5)  

  Then what we need to do is write the full path to that value in `variables`. It's simple

    * For dictionaries use dots (`.`) and then the name of the dictionary you need to access.
    * For list use indexing (e.g. `[0]`, `[1]`, ...) to access the value you want.
  
  So in this case we will write it as

  ```json
    {
        ...
        "variables": {
            "Intimacy": "stat.f.state.love"
        }
    }
  ```

  But how about a list?, well in this example, we want to also get the first item in `Hxns_v` list.  

  ![image](https://github.com/Galactic647/Tyrano-Save-Reader/assets/44773161/5c24f99b-cfae-40f8-b412-82856b1ceb14)
  
  Following the instruction will give us this result.

  ```json
    {
        ...
        "variables": {
            "Intimacy": "stat.f.state.love",
            "First Hxns": "stat.f.Hxns_v[0]"
        }
    }
  ```
  
* Now after filling all that, you can then save the file into the `templates` folder in the same directory as the tool. Next time you launch the tool for the same game, it will be detected automatically. You can save it into another folder inside `templates` or if you want to get organized then you can also create several templates of the same game, you can also group them up into a folder.

  As long as the template is in the `templates` folder, the program will find it. However if there are more than 1 template for a game then it'll choose the first one, so you need to manually pick the right version for those situation.

-------------------

# Example of an actual template

Here's an actual template for the game `My Neighbors Lonely Wife 2` (Don't ask why I play this pls).

```json
{
    "game": "My Neighbor's Lonely Wife 2",
    "game-executable": "Neighbor_Madam2.exe",
    "save-tabs": 5,
    "save-slots-per-tab": 5,
    "parsed-slot-style": "{tab}-{tab_slot}",
    "slots-to-check": ["1-1"],
    "variables": {
        "Name": {
            "First Name": "stat.f.pname1",
            "Last Name": "stat.f.pname2"
        },
        "Day": "stat.f.day",
        "AP": "stat.f.status[0][1]",
        "Max AP": "stat.f.status[0][2]",
        "Cash": "stat.f.status[1][1]",
        "Expected Salary": "stat.f.status[2][1]",
        "Report Progress": "stat.f.status[3][1]",
        "Study Points": "stat.f.status[4][1]",
        "Abstinence": "stat.f.status[5][1]",
        "Stamina": "stat.f.status[6][1]",
        "Player Stats": {
            "Knowledge": "stat.f.status[7][1]",
            "Conversation": "stat.f.status[8][1]",
            "Taste": "stat.f.status[9][1]",
            "Books": "stat.f.status[10][1]",
            "Cooking": "stat.f.status[11][1]",
            "Fashion": "stat.f.status[12][1]"
        }
    }
}
```

  You can download this template in the release.