# # The dice example

## What it does
The dice example is a simple dice-roller for a hand of dice. The data of how many dice and how many sides they have is held within the Hand object in [```Dice```](src/dice/dice.py) , which can be rolled with ```roll()```. [```Main```](src/dice/__main__.py) simply constructs the class in a variable and rolls it, printing the result of each dice and their total.

The subdivision of tasks within the Dice file is as follows:
- ```Die``` holds two methods, it's own constructor which defines the characteristics of the dice, taking a sides and rng parameter enabling the constructor to customize it and for it to be tested, and ```roll(self)``` which handles the actually generating a random number with the provided random number generator class.
- ```Hand``` is initialized with an amount of dice it should have (each which then it constructs) and also an rng algorithm which it then injects into dice. When ```roll(self)``` is called, it calls the ```die.roll(self)``` for each dice. Lastly, ´´´total(self)´´´ aggregates the value of each roll.

Both of these classes have their constructor variables with default parameters, defaulting in 5 die, each with 6 sides, utilizing random.Random() as their randomizer class.
## The code
There is an observation of something I suspect handicaps, if slightly, the versatility that the dice-rolling implementation as a whole might have, and it is in the relationship that Hand and ```Die``` have with eachother, or rather what they could enable.

```    
def __init__(self, sides: int = 6, rng: random.Random | None = None) -> None:
        if sides < 2:
            raise ValueError(f"a die needs at least 2 sides, got {sides}")
        self.sides = sides
        self._rng = rng or random.Random()
        self.value: int | None = None 
```
The initialization of the ```Die``` class enables a variety of sides to be assigned *per each dice*, therefore enabling one to have a granular approach: one could, with this, have an object representing an 6-sided die and a 20-sided die living next to eachother. What prevents this possibility from being a functional characteristic is hand's initializator.
```
    def __init__(self, count: int = 5, rng: random.Random | None = None) -> None:
        rng = rng or random.Random()
        self.dice = [Die(rng=rng) for _ in range(count)]
```
Which only contemplates that a user of this class might wish to vary the amount of dice rolled, but not how many sides each ought to have, a simple establishment of an int list with each one representing an int value could allow for a more granular creation that might be of interest for certain projects. 
## Measurements
| Method                  | Cyclomatic complexity | Cognitive complexity |
|-------------------------|----------------------:|-----------------:|
| `Die.__init__`          |                3     |                2 |
| `Hand.__init__`         |                3     |                1 |
| `Hand.total`            |                3     |                1 |
| `Hand.roll`             |                2     |                0 |
| `Die.roll`              |                1     |                0 |
## Test coverage
![Dice package coverage report, all code lines have green at the very start, indicating that they're being covered by a test.](img/coverage.png)

*Figure 1. `dice.py` coverage report indicating how each one of the code lines is being covered by the tests, thus leaving no line of code that is never being ran by them.*
## Diagrams
```mermaid
classDiagram
  Hand *-- Die
  class Hand {
    +int count
    +random.Random|None rng
    +init(count, rng)
    +roll() list[int]
    +total() int
  }
  class Die{
    +int sides
    +int|None value
    +random.Random|None rng
    +init(sides, rng)
    +roll() int
    }
```
```mermaid
flowchart TD
  A[Main creates a Hand object with default parameters] --> B[Hand creates 5 dies]
  B --> C[Each die is created with 6 sides]
  C --> D[Main calls Hand.roll]
  D --> E[Hand calls roll in each die]
  E --> F[Each die returns a random number to hand]
  F --> G[Hand returns all dice rolls in a list to main]
  G --> H[Main calls hand.total in the line printing the totals]
  H --> I[Hand aggregates all the values each die holds; the last roll's results. returns it to Main]
  I --> J[Main finally prints the results, joining the values list and adding an = totals.]
```