# Building your state machine
When you launch [finsm](https://finsm.io), you'll be in Build mode by default. This
is where you can make changes to your machine, including adding states, moving states,
adding transitions, dragging transition arrows, editing state and transition labels,
and designating states as final states.

## Creating states
States can be created by Shift-clicking anywhere on the screen
where there are no states currently. A default state name will be given,
which can be changed (see below).

## Creating transitions
### Transitions between states
To create a transition arrow between two states (or a self-loop to one state),
start by hovering over the edge of the source state. A circular (+) button
will show up to indicate that an arrow will be adding starting at the current
state:
<insert image>
Next, hold down the left mouse button to begin creating an arrow:
<insert image>
Keeping the mouse button held down, drag your mouse over top of another state.
The state will light up in a bold blue line to indicate that the arrow will be
attached there. To create the arrow, simply let go of the mouse button. A new
transition will be created.
### Self-loops
To create self-loops, drag the arrow's head to the state in which you started.
The state will also light up and the arrow's shape will change to indicate that
a self-loop will be created.