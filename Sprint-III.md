## Table of contents

- [Daily meetings](#daily-meetings)
- [Sprint planning](#sprint-planning-meeting)

## Daily meetings

### Nov 28, 2017
We will have a meeting today to discuss the main objective for the Sprint III, which is interaction between interface and database, now that we have covered both parts in the previous Sprints. As this Sprint will last for two weeks, we will have another meeting shortly to discuss which functions are going to be our primary goal (priorities) and how to work on it.

### Nov 29, 2017
Today the meeting will consist mainly of debating which functionalities we should do for this Sprint. The main idea is to implement as many funcionalities as possible, but taking into account the deadline and timespan of this Sprint, we have narrowed down and set our priorities to the following:

1. HTTP + Layouts (the connection between android and API)
2. User Authentification (Login page, create new user, login as existing user)
3. Other functionalities (mainly the ones we have been able to test the API)

This Sprint, same as the others, the implementation and development procedure will be worked in **parallel**. We will also create the kanban once we have decided on the weight of each task.

### Nov 30, 2017
As discussed in yesterday's meeting, we will be focusing on HTTP implementation. If we manage to finish it, we will also be starting with the shared preference implementation.

### Dec 01, 2017

Requests involve sending cookies with it, to maintain the sign in status (session). Today, we want to make that the whole requests base is complete so that we can focus on each of the activities content later.

We also want to improve our current project structure to handle a variable API URL, in order to be able to switch between our local and remote servers.

### Dec 02, 2017

We'll be working on HTTP interaction of the first Android activities. That is authentication and events. We expect the very first ones to take slightly longer, due to having to do some research on form validation and such. By the end of the day we expect our application to be able to handle signed in users as well as to do publish some auction specific content to our server.

### Dec 03, 2017

Authentication logic works, it's time to finish the sign in / up layouts, including validation. We also want to improve our HTTP handler so as to handle edge cases which weren't considered up until now (such as a server timeout).

Also, we'll work on the creation and list of events. This time, not just with the layout but also exchanging information with the API server.

If we got enough time, we'll also start working on the profile page, the information of which will also be gathered from the API.

### Dec 04, 2017

We analysed the current status of the application, and we've found that there are a few things that have to be changed in order to proceed with the bidding, and the remaining user stories. Although we won't have enough time to tackle them all in a day, we'll keep them written down.

- Events should have a status field, which keeps track of the different states (active, closed, in progress, finished).
- Auctions should be declined, instead of deleting them immediately.
- Time should be able to be expressed in minutes and hours, instead of seconds.

Profile is half way done, we also have to work on it today.

## Sprint Planning Meeting

Having done most of the Android part in the first Sprint and almost all of the backend api during the second, the objective of this Sprint will be to interact both parts into a whole. 

There will be also some minor changes to the interface of Android, such as Homepage, relocating the buttons, adding Profile change functionality and so on that we have been reviewing and revising throughout the previous Sprints.