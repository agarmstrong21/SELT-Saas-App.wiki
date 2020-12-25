## Pivotal Tracker

[Pivotal Tracker](https://www.pivotaltracker.com/n/projects/2474452) 

## Summary 

Our project is partnering with Professor Hans Johnson and the other instructors to create a SAAS product to help Hans and his family play card games during COVID-19. While COVID-19 is still a pandemic, it is hard for families to physically meet and see each other, so instead, many families resorted to virtual meetings. This includes the Johnson family. While seeing family virtually is great, you aren't able to interact with them the same way as families would physically, this includes playing games. To help the Johnson family, Professor Hans Johnson asked our team to create a software that helps his family play any known card game. 

This software must not tailor to any particular card game, but must be able to be tailored to each game. Therefore, there are no rules, little to no constraints, and free to change itself without any pushback. But this software should keep three different functions within this application, no matter the circumstances. These three functions should be as followed, the draw pile, the discard piles (also known as sinks), and each player's hand. 

Our project will implement TDD using Cucumber, Capybara, and RSpec tests, to implement user stories. Thus we will create functionality to what we would like to see within our project. Our user stories are listed here on [Pivotal Tracker](https://www.pivotaltracker.com/n/projects/2474452). We plan on doing all basic barebones functionality, like drawing cards, creating cards, creating hands, and creating players, then we will add additional functionality like creating multiple sinks, a reset button, and other functionalities. We hope to create a barebones web application that will allow multiple users play at once, then add all of our additional functionalities we would to see in our project. 

## User Interface

Our project will implement this idea for user interface. 

![User Interface for Product](https://github.com/agarmstrong21/SELT-Saas-App/blob/master/Selt%20UI%20Mock%20Up.jpg)


## Prompt

Here is a rough prompt of our project. 

Hello software development team.

This quick note should stand in as the first "customer contact" for the SELT 2020 project.  Your teams should start meeting NOW.  The project has started !! :)

My extended family (my parents, my college age children) has weekly zoom meetings where each of us is located in different cities.

We love to play card games, but currently the social distancing requirements prevent us from being in the same room.

I would like your team to develop a SAAS based web interface to facilitate a simulated deck of cards, and simulated way of exchanging cards between players, and various "sources" (i.e. draw piles) and sinks (i.e. discard piles, player winning piles, etc.).

The solution MUST have a database driven persistence layer.  (HINT: You may want to think of this as an "inventory" system for a warehouse, where individual cards must be monitored, and moved around between shelving units.)

NOTE: YOU MUST NOT  IMPLEMENT RULES TO CARD GAMES, but rather you must implement features that facilitate gameplay were the participants understand and self monitor following the rules.

Constraints on the final project will (purposefully) be slowly released over the next few weeks, and some details of the project will (purposefully) be changed as we near the end of the project.

The PRIMARY goal of the final project is to exercise good software engineering process. Your teams must demonstrate both product and process to the instructors.