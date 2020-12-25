### Features We Intended to Complete
* Create a card
* Create a sink
* Create deck
* Create a hand
* Shuffle the deck
* Have a player with a hand
* Draw a card to hand

### Features We Completed
* Create a card (Branch/ID #175530582)

<img src="https://github.com/agarmstrong21/SELT-Saas-App/blob/master/images/LoFiDiag_175530582.jpg" alt="Lo-Fi Create a Card" width="300"/>

* Create a sink (Branch/ID #175530796)

<img src="https://github.com/agarmstrong21/SELT-Saas-App/blob/master/images/LoFiDiag_175530796.jpg" alt="Lo-Fi Create a Sink" width="300"/>

* Create deck (Branch/ID #175530633)

<img src="https://github.com/agarmstrong21/SELT-Saas-App/blob/master/images/LoFiDiag_175530633.jpg" alt="Lo-Fi Create a Deck" width="300"/>

* Create basic front end to showcase work (Branch/ID #175644560)

<img src="https://github.com/agarmstrong21/SELT-Saas-App/blob/master/images/LoFiDiag_175644560.jpg" alt="Lo-Fi Initial Deployment" width="300"/>


### Issues Encountered and Actions Taken to Mitigate
We encountered issues throughout this iteration including:

* **Upfront relational database planning**- We spent a lengthy amount of time discussing the best route to take for database setup to mitigate issues down the road.
* **Time constraints**- A couple stories took longer than intended due to the discussions above so we had to move a few stories back to the icebox to account for this time loss.
* **User stories encompassing others work**- Since this is the start of our project our stories often went off of one another. (E.g. A pile uses cards, a deck is a pile that uses cards, etc.) This resulted in a need to wait to begin certain tasks. Going forward this should be less of an issue since our foundation is laid and we will work to mitigate it by having stories that can be done concurrently in the next iteration.
* **Initial deployment**- We ran into a few errors when trying to do our Heroku deployment which took a bit of time to debug.
* **Gemfile and gitignore**- We had to debug some issues with our gemfile based on our file versions and groups. We also had to debug issues with gitignore because we were committing 17000+ files of local file generation.