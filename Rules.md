# Brief summary

In Agent Game, two or more teams of agents fight for survival in a small arena. The agents start with a fixed amount of energy which they lose over time and may replenish by picking up periodically spawning energy drinks. When an agent reaches 0 energy, it is eliminated from the game. Teams are eliminated when all their agents are eliminated. The last remaining team wins the game.

# Precise rules

## Arena

- the arena is a rectangular area enclosed by walls, divided into cells
- each cell may be occupied by at most 1 agent at a time
- energy drinks spawn periodically in random cells (selected from the set of free cells with uniform distribution)
- a cell is free if it does not contain an agent nor an energy drink

## Teams

- teams are comprised of any number of agents
- teams are eliminated when all their agents are eliminated

## Agents

- agents start with _ initial energy
- agents lose _ energy each turn
- if an agent's energy is reduced to 0, it is eliminated from the game
- if an agent steps on a cell which has an energy drink, the energy drink is consumed and the agent replenishes _ energy
- each turn, an agent may:
  - TODO

## Gameplay

1. Each agent of each team is placed in a free cell
2. Agents take actions turn-by-turn, in a fixed order
3. The game ends when only 1 team remains