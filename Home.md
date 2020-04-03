Key links:

* menu
* git repo
* chat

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

The matches are represented on the menu by ‘flags’, which inherit their colours from the behaviours involved in the match. 

There are three main types of flag for three main types of match:

* All colours: These are free-for-all game configs where there’s at least one snake of every behaviour. There’s one big flag for each config.
* One colour: A single behaviour is involved in this game. Single colour flag grids have game configs  as rows.
* Two colours: A Vs. style game with two behaviours involved. There is a grid for each Vs. style game config, showing every combination of behaviours both ways around.

## Game modes


# The tournament

# How to write an entry

# How the competition works

