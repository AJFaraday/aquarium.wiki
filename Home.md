Key links:

* Menu: https://ajfaraday.github.io/aquarium/menu.html
* Git repo: https://github.com/AJFaraday/aquarium
* Chat: 

Meet the never-spotted translucent water snake.

(Gif here?)

They are found in a variety of colours, principal diet is small blue squares, and their primary goal in life is to survive for at least 5 minutes.

You can watch their antics at ajfaraday.github.io/aquarium/index.html

The object of this challenge is to write a JavaScript class to instruct the behaviour of a never-spotted translucent water snake, to help it survive and score more points than any other snake.

# How the game works

* The game takes place in some 2 dimensional water. In Standard Mode™️, this is 1024 pixels wide and 768 pixels high.
* Time moves in ‘ticks’, 100 ticks per second.
* The game ends when there are no more snakes left, or 5 minutes (30,000 ticks) have elapsed.
* You can press S on the keyboard to scroll through pages of live statistics about the game.

## Anatomy of a snake

* A snake consists of one head, and one or more (or fewer) tail segments.
* The first tail segment follows the head.
* Subsequent tail segments follow each other, in sequence.
* Each snake starts each game with 2 tail segments and 20 hit points (Hp).

## The movement dynamic

Never-spotteds are always on the move, they can’t stop, they just keep going. 

* Snakes start with a speed of 20 Speed Units (Su).
* They turn towards a target at a constant turning speed.
* If they reach the target and the target is not changed, they will begin to orbit the target.
* You can not control the snake's movement directly, only change it's target.

## The eating dynamic

Water snakes survive by eating small blue squares known as food.

* Foods are introduced to the environment at intervals determined by the game mode.
* If a snake eats food (it’s head comes into contact with it):
  * The snake scores one point. 
  * It will speed up by 0.1 Su.
  * It will gain 1 Hp.
  * It will grow by 1 tail segment.
  * It’s starvation timer will reset.

## The Starvation Dynamic

Translucent water snakes can’t live very long without eating. The time has come to consider what happens when they can not eat.

* Snakes have a starvation interval of 500 ticks.
* Their starvation timer will reset if they eat food or bite another snake’s tail.
* If 500 ticks elapse without the timer resetting, the snake will shrink by 1 tail segment.
* If 500 ticks elapse without the timer resetting, and it has no tail segments, it will die of starvation. 

## The biting dynamic

Snakes are highly competitive, and will bite any tail they come into contact with. But snake isn’t their natural diet and they’ll only eat enough to stave off starvation.

* The head, and first two tail segments, can not be bitten.
* If a snake bites another snake’s tail:
  * The biter scores one point.
  * The biter speeds up by 10% of the bitten snake’s Sp.
  * The biter’s starvation timer is reset.
  * The bitten tail segment, and all subsequent tail segments are removed.
  * For each removed tail segment, the bitten snake loses 2 Hp.
  * The bitten snake’s speed resets to 20 Su.
* If a snake bites it’s own tail:
  * It’s speed is reset to 20 Su.
  * The bitten tail segment, and all subsequent tail segments will be removed.
  * For each removes tail segment, the snake loses 2 Hp.
* If a snake is reduced to 0 or fewer Hp, it will die.

## The fossil bed

When a snake dies, it leaves a pale imprint on it’s final position.

* A snake can die from starvation, being bitten, or by leaving the field of play.

## Scoring

A snake can gain points by:

* Eating a food
* Biting another snake
* Plus a bonus point for every 500(?) ticks it survives for.

In game modes where there is more than one snake of the same behaviour, an average of their scores will count towards the overall total.

## “Randomness”

The game uses seedrandom to produce consistent results from Math.random(). This means that snake positions, food placement, random snake decisions and ultimately results will be identical each time a game is started with a specific configuration.

I’ve done this so the tournament can be run quickly with consistent results. It will also allow you to re-run tournament matches and see exactly what happened.

Note: The seed used for randomisation can _and will_ change without warning. When I eventually close the challenge, the final scores will be decided on a never-before used seed.

# The Menu

The game menu can be found at https://ajfaraday.github.io/aquarium/menu.html, or accessed by pressing m at any point during a game.

## Config form

* Snake - Select a behaviour to be highlighted throughout the menu. Links to all other matches will be disabled.
* Standard - If this is selected, matches will take place on a 1024 x 768 field. The same size used for the tournament.
* Stats - Select which page of stats you’d like to see. You can change this during a match by pressing s to scroll through the stats pages.

## Leaderboard

The leaderboard, beside the Config form shows the current official scores. The top three and the currently highlighted behaviour are always visible, and you can click ‘Show All’ for a complete table.

Hovering over a behaviour name will show you a list of the matches it has won (highest average score).

Clicking on a behaviour name will take you to a complete list of its matches. In this list you can hover to see the scores of all behaviours in a match, or click to see the match replayed.

# Matches

The matches are represented on the menu by ‘flags’, which inherit their colours from the behaviours involved in the match. 

There are three main types of flag for three main types of match:

* All colours: These are free-for-all game configs where there’s at least one snake of every behaviour. There’s one big flag for each config.
* One colour: A single behaviour is involved in this game. Single colour flag grids have game configs  as rows.
* Two colours: A Vs. style game with two behaviours involved. There is a grid for each Vs. style game config, showing every combination of behaviours both ways around.

## Game modes

A successful snake behaviour will thrive in a wide variety of environments, and with any rival the challenge throws at them.

To test every aspect of a snake’s abilities, the tournament involves a number of different game configurations.

* Battle Royale - All Snakes: One snake of each behaviour starts together and competes for the same food.
* Big Swarm Mode - All Snake’s: In this mode there will be 10 snakes of each behaviour. It’s a real crush BUT _this is a high food environment_! A new food is introduced every 5 ticks, 20 foods per second. This means big rewards for snakes which survive the initial crush.
* Famine Mode - All Snakes: Just like Battle Royale except famine mode is engaged. To test your snake’s ability when food is scarce, every time a food is consumed, the interval in which new food is introduced increases by 5 ticks.
* Solo on Grid - Only one snake participates. The game begins with a grid, where the whole field is filled with food in 100 pixel intervals. No new food will be introduced. To beat the grid, take the food, avoid biting your tail and survive.
* Swarm Mode - Only one behaviour participates, but there are twenty different snakes of the same behaviour. The average of their scores counts towards the tournament. How will your snake coexist with 19 identically coded companions?
* Famine Mode: Your snake takes on its own famine mode challenge. Each food it eats will increase the interval new food is introduced in by 50 ticks.
* Duel: Two snake’s of (usually) different behaviours compete directly for the same food. (If they’re both the same behaviour, the result is averaged).
* One Vs. Five: A single snake (top-left of the flag) takes on a gang of five which all have the same behaviour (bottom-right of the flag). The odds of surviving are in favour of the gang, but the single snake doesn’t have to share it’s points.
* (Vs.) Famine Mode: Two snake’s compete with famine mode engaged. Each food eaten will increase the food spawn interval by 10 ticks.
* (Vs.) Grid Mode: Same as grid mode, no new food will be spawned but two snakes will take their place on the grid.

# The tournament

The tournament is run as a command line script which runs every match available in the menu and records all the scores. This will run automatically and be added to the repository when entries are added or modified.

The results of the tournament will be viewable:

* At the top of [the menu](https://ajfaraday.github.io/aquarium/menu.html)
* On the [matches page](https://ajfaraday.github.io/aquarium/matches.html)
* On the snippet at the bottom of this post.

You can also see more detailed results of any match by hovering your mouse over a flag in the menu.

# How to write an entry

First, set up a local instance of the Aquarium software:

* Install npm
* `git clone git@github.com:AJFaraday/aquarium.git`
* `cd aquarium`
* `npm install`
* `sudo npm install terser -g`
* `./run_matches.sh` # It should take a little while to run the tournament.
* Test the game by opening index.html in a browser.
* Get to the main menu by opening menu.html in a browser.

Next, create your snake behaviour (using name 'mysnake' as an example)

* `cp template_behaviour.js default_behaviours/mysnake.js`
* Change 'Template' to the camel-case name of your behaviour, twice on line 5.
* Change the `name()` and `colour()` functions to something you can recognise.

To see it in action ():



Check it's ready for 

# The API



