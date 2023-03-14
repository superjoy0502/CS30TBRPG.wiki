JEIM provides a specific file syntax for users to add their own custom scenario to the Text-Based RPG.

For all scenario files, [[JSON| https://www.json.org/]] file format is used.

Users can make their own scenarios and play them by following these specific steps:

1. Add your scenario to `scenarios.json`
    1. What `scenarios.json` is for
    2. How to add your scenario to the list
    3. `ScenarioOutlines`
2. Create your scenario JSON File
3. Write your scenario

## Add your scenario to scenarios.json
### What `scenarios.json` is for
`scenarios.json` is located in the `resources/` directory.

`scenarios.json` contains all scenarios playable by the player, and if a scenario is not listed in the file, then it will not be displayed in-game as a playable scenario.
### How to add your scenario to the list
In `scenarios.json`, there is an array of `ScenarioOutline` objects.
You should add your own `ScenarioOutline` object as an item of the array with proper JSON syntax.

Here’s an example of how to add your own `ScenarioOutline` object.

Before:
```json
[
  {
    "title": "The Burial of Littlebird",
    "author": "@9bee_16",
    "translator": "@tonerico_24",
    "link": "https://tonerico.postype.com/post/8823820",
    "runtime": 0,
    "tags": ["Mystery", "Thriller", "Horror"],
    "filename": "Littlebird"
  },
  {
    "title": "Atopos",
    "author": "@9547wmtjt_TRPG",
    "link": "https://9547wmtjt.postype.com/post/3936665",
    "runtime": 90,
    "tags": ["Apocalypse", "Drama"],
    "filename": "Atopos"
  }
]
```
After:
```json
[
  {
    "title": "The Burial of Littlebird",
    "author": "@9bee_16",
    "translator": "@tonerico_24",
    "link": "https://tonerico.postype.com/post/8823820",
    "runtime": 0,
    "tags": ["Mystery", "Thriller", "Horror"],
    "filename": "Littlebird"
  },
  {
    "title": "Atopos",
    "author": "@9547wmtjt_TRPG",
    "link": "https://9547wmtjt.postype.com/post/3936665",
    "runtime": 90,
    "tags": ["Apocalypse", "Drama"],
    "filename": "Atopos"
  },
  {
    "title": "The Legend of Jedla",
    "author": "@Jintendo",
    "link": "https://example.com",
    "runtime": 10,
    "tags": ["Adventure", "Fantasy"],
    "filename": "Jelda"
  }
]
```
Make sure you always add a comma after the previous `ScenarioOutline` object.
### `ScenarioOutline`
A `ScenarioOutline` object could be confusing, but it is just a term to reference the stuff inside the curly brackets `{}` in `scenarios.json`.

A `ScenarioOutline` contains:
* title (required) - The title of the scenario. This displays in the `Choose a scenario` menu.
* filename (required) - The name of the scenario file in `resources/scenarios/` that corresponds to the `ScenarioOutline`.
* author - The author of the scenario.
* translator - The translator of the original scenario (if exists)
* link - The link directing to the original scenario
* runtime - Approximate time consumed to play the scenario (in minutes)
* tags - An array of String that contains various tags you want to add for describing the scenario.