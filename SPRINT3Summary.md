### Summary
For our Final Sprint, Sprint 3, we intended on finishing our project strong with the time we had left. From the last sprint, we had quite a bit left to do. More front end development, managing sessions, third party authentication, and much more. As a team, we compiled a list of stories of what we thought we could get done in the time we had left. These stories included 'Shuffle the Deck', 'Player hand Visualization', 'Third Party Auth', and much more. 

Sadly, our team could not accomplish everything that we wished for. But we did learn a lot about past mistakes and overseen issues from previous stories. We were still able to accomplish a lot, but could not finish everything.

Our list of stories that we intended to complete will be listed below...

#### Features We Intended to Complete
* Shuffle the Deck
* Card.png
* Session Token
* Player Hand Visualization
* Front End Dropdown Menu
* Add Piles Button
* Link Player with a Hand
* Third Party Auth
* Add Player to Session Token

This was the intended list to complete by the end of our final sprint. With our project coming to a close along with our semester, we as a team, had quite a bit to accomplish inside and outside our project. We didn't finish our project like how we wish we did, but we did get to a point where we were satisfied with our work.  



### Features We Completed
* Shuffle the Deck (Branch/ID #175530653)

<img src="https://github.com/agarmstrong21/SELT-Saas-App/blob/master/images/LoFiDiag_175530653.jpg" alt="Lo-Fi Add Pile Types" width="300"/>

* Card.png (Branch/ID #175531002)

<img src="https://github.com/agarmstrong21/SELT-Saas-App/blob/master/images/LoFiDiag_175531002.jpg" alt="Lo-Fi Add Pile Types" width="300"/>

* Session Token (Branch/ID #175649647)

<img src="https://github.com/agarmstrong21/SELT-Saas-App/blob/master/images/LoFiDiag_175649647.jpg" alt="Lo-Fi Add Pile Types" width="300"/>

* Player Hand Visualization (Branch/ID #175678049)

<img src="https://github.com/agarmstrong21/SELT-Saas-App/blob/master/images/LoFiDiag_175678049.jpg" alt="Lo-Fi Add Pile Types" width="300"/>

* Front End Dropdown Menu (Branch/ID #175678040)

<img src="https://github.com/agarmstrong21/SELT-Saas-App/blob/master/images/LoFiDiag_175678040.jpg" alt="Lo-Fi Add Pile Types" width="300"/>


### Issues Encountered and Actions Taken to Mitigate
We encountered issues throughout this iteration including:

* **Time Constraints**- This time of the year, we are coming to a close with all of our classes, recently got back from fall break, and are preparing ourself to finish our classes strong. We as a team, had a lot to finish before we are complete. We put countless amount of hours into all of our projects, in and outside of this class. Sadly, with short time frame, and an endless list of things to get done, we were not able to finish our project to where we would have liked it. But we did make it to a point where we were satisfied with the end result. We have created an amazing front end, a user friend webpage, a connected front and back end, and a properly working backend. Though we didn't get to finish our project fully, we are glad that we made a great product. 

* **Overseen Complications**- As we worked on many stories, we encountered several problems that ended up with us changing plans of our story. Especially the user story 'Front End Dropdown Menu.' We as a team, wanted each pile and card to have it's own individual dropdown menu that will list the possible moves and actions the pile or card can do. We discovered using the method `onclick`, `onmousedown`, and its sister methods, they all have one falling out feature that we overlooked until we encountered it. We used these methods within for each loops to create the `n` number of piles or cards that will have dropdown menus. But doing this, we overlooked one fall back about the `onclick` methods. This fall back is that the `onclick` method does not perform until the for each loop is complete. Therefore, whenever we clicked on one pile to do the `onclick` action, this action performed for each pile. We solved this problem with redesigning our story to use forms instead. We created several different forms that are similar to the actions that we wanted in each dropdown menu. Even though we had to scratch the idea of using dropdown menus, we were able to use forms to accomplish the same feat.