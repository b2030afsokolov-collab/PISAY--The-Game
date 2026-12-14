# Project Proposal:

### Project Title or Name of the Application    :    PISAY: The Game
### Section    :    9 - Rubidium
### Group Members  :  CORPUZ, PIALAGO, SOKOLOV
### Date (Proposal Date)  :  Dec 14, 2026

#

### Project Description:
A brief summary of the project is as follows:
  - PISAY: The Game is a text-based visual novel (without graphics) where you play across a full school year in Pisay.
  - Each moment/event sets you up with familiar experiences, where you may pick from a few choices to determine what happens next.
  - Along your journey, you will meet a few classmates, and eventually choose who you would like to get "close" with, A.K.A. choosing their "route."
  - Each route has different lore, storylines, and content to unpack.
  - **NEED FOR IT:** It allows players to experience a light but relatable story game about Pisay, allowing newcomers for a preview at campus life, or for older players to try to relive their life in Pisay or experiment with other paths.

#

### System Components, Features, and Expected Outputs:
***Four (4) Main Classes:***
  - `Player`: This is the player/user. It keeps track of everything the player inputs. These may include the player's name, grades (updated via occasional skill-checks), and classmate chosen (starts off as solo until a classmate is picked).
  - `Scene`: This contains the moments in the story. It holds the narration text, which route it belongs to, and shows the options for that moment
  - `Choice`: This contains the choices for a moment. It holds the option text, the resulting line after you pick it, an occasional possible skill-check that may lower/raise the player's grades, which classmate/route you picked, and which scene comes next.
  - `Game`: This runs the whole story from start to finish. It creates your student, displays each scene in order, moves to the next scene based on your choice, shows your ending at the end of the school year, and lets you replay.

#### ***Attributes and Methods:***
- `Player`: Attributes `name`, `grades`, `route`  -  Methods `updateGrades(update)`, `chooseRoute(routeName)`
- `Scene`: Attributes `sceneName`, `text`, `route`, `choices`  -  Methods `show()`
- `Choice`: Attributes `option`, `reply`, `skillCheck`, `gradeChange`, `setRoute`, `nextScene`  -  Methods `selectChoice(player)`
- `Game`: Attributes `player`, `scene`, `currentScene`  -  Methods `start()`, `loadNextScene()` `ending()`

#### ***How they interact:***
`Game` starts by creating the `Player` and loading the `Scene` that matches `currentScene`, then `Scene` runs `show()` to display the story text and its list of `Choice` options. When you pick an option, `Choice` runs `selectChoice(player)` to print the reply, update `Player`'s grades or route if needed, and return `nextScene`, which `Game` passes into `loadNextScene()` to load the next moment until the year ends and `ending()` plays.

### Mermaid Diagram:

```mermaid
classDiagram
    class Game {
        -Player player
        -List scene
        -string currentScene
        +start() void
        +loadNextScene() void
        +ending() void
    }

    class Player {
        -string name
        -float grades
        -string route
        +updateGrades(float update) void
        +chooseRoute(string routeName) void
    }

    class Scene {
        -string sceneName
        -string text
        -string route
        -List choice
        +show() void
    }

    class Choice {
        -string option
        -string reply
        -bool skillCheck
        -float gradeChange
        -string setRoute
        -string nextScene
        +selectChoice(Player player) string
    }

    Game "1" *-- "1" Player
    Game "1" o-- "1..*" Scene
    Scene "1" *-- "1..*" Choice
    Choice ..> Player

```

### Goals:

PISAY: The Game aims to give newcomers, current Pisay students, and alumni alike a light, relatable, and fun storyline VN, while keeping the code neat with four (4) major classes, and easy to add updates later on.


**Objective 1**: Create story scenes with clear narration, numbered choices, and replies for each pick.

**Objective 2**: Track the player's name, grades from occasional skill-checks, and chosen classmate routes.

**Objective 3**: Connect the whole school year from start to finish with route-based endings, and allow the player to replay via a replay option.

### Message to Sir Roy :>

We personally like story-telling games and writing stories alike. Through this project, we not only incorprate coding itself, but are able to connect it with our personal interests. Choosing the theme of Pisay also relates it to our student lives, and making a game **about** Pisay is best made by Pisay students themselves. Creating this project allows us to use the experiences we have in this school to a relatable and interactive game... Also we really worked hard on this so please sir 🥺
