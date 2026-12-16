# The Daily Equilibrium

A newspaper-themed browser game about supply and demand. Read a headline, call which curve shifts, and watch the market react.

## Features

- **Play the news:** 8 random headlines per game, drawn from a set of 12, with an explanation after every answer
- **Policy lab:** shift the curves and test a tax, price ceiling or price floor
- **Live results:** price, quantity, consumer and producer surplus, tax revenue and deadweight loss

## Run it

Download `index.html` and open it in a browser. There is nothing to install.

## How it works

The market uses two linear curves:

- Demand: `P = a - Q`
- Supply: `P = c + Q`

`solveMarket()` finds where they meet, then applies the selected policy. The graph is an SVG redrawn whenever the market changes.

With a price control, the surplus figures assume the units go to the buyers who value them most (or come from the sellers with the lowest costs).

## Built with

HTML, CSS and JavaScript, with no libraries.

## Ideas for later

- Headlines that shift both curves at once
- Adjustable elasticity
- A saved high score
