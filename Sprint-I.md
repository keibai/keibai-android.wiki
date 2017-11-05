## Table of contents

- Daily meetings
- Sprint planning
  - Data models
  - Mockups and Navigation

## Daily meetings

### Oct 25, 2017

Today we've drawn the paper mockups, and we've also taken this opportunity to figure out the details that weren't very clear at first. 

We have the high-fidelity mockup and models left to define, and also the technology that we're going to use in this project (as well as the setup of the repository and such). We also have to further discuss about the business models.

### Oct 26, 2017

Today we have defined some Data Models. We have:

```
1. Users
	- ID: Integer
	- Username: String
	- Password: String
	- Email: String
	- [Additional Information (age, gender, address...)]
2. Item
	- Name: String
	- ID: Integer
	- ID_Auctioner: Integer (FK: Auctioner ID)
	- Starting Price: Float
	- [Final Bidding Price: Float]
	- [ID_Bidder: Integer (FK: Bidder ID)]
	- [Final Price Unsold: Float]
3. Transaction
	- ID_Auctioner: Integer (FK: Auctionar ID)
	- ID_Bidder: Integer (FK: Bidder ID)
	- ID_Item: Integer (FK: Item ID)
	- Final Bidding Price: Float (FK: Item Final Bidding Price)
	- Payment Method: String
```

We think these are the most important ones and by next meeting, we will have a more complete Data Model Set and also maybe the relation graph UML drawn too.

### Oct 27, 2017

During this meeting we have reviewed the first version of the data models, and we have created a better version. We have also started to create the mockup screens using a wireframe program.

On the other hand, we have been reviewing Heroku, a platform where we can deploy our web service for free (with some limitations, for example they only support Tomcat servers). Also, we have tested Intellij Idea IDE to develop the web service.

### Oct 28, 2017

Today we've finished the high-fidelity mockups, as well as a the UML version of the data models. We have also described the navigation according to other data models and mockups. We believe we are ready to start to start developing the project, as we all have a clear idea of the project functionality and how it does have to work.

Additionally, we have read some more Heroku documentation, so as to have to have CI Travis to work with it (but it's still a work-in-progress).

### Oct 30, 2017

We've focused our work onto the proper setup of the sprint. That means: setting up the repos as they should, configuring zenhub and sprint milestones, organizing boards, etc.

We have also started a wiki were we will write everything about each sprint: daily meeting, sprint meetings, and other relevant stuff about the project (such as future ideas).




## Mockup Navigation

### Homepage:

[[https://i.imgur.com/hjaQrOl.png]]

This is the screen of the homepage. You will arrive at this screen once you have signed up.
Navigations:
Search: 	Search for an event
New:		Create a new event
Add:		Add credits to your account. Credits are the currency we use to bid in     
                            the auction.

Starting from left to right for the lowest four icons:
First icon:	Return to Homepage
Second icon:	See active events	
Third icon:	See recent activities
Fourth icon:	See your user profile

### Sign-Up:

[[https://i.imgur.com/l1JQO6i.png]]

This is the screen of sign up page which you will arrive at the first time you open the application. In order to register, you have to fill in all the fields as indicated and then press the button submit. Once done that, you will arrive at the Homepage screen

### Sign-In:

[[https://i.imgur.com/KbLrwwM.png]]

This is the Sign-in Screen. Once you have signed up, the next time you open the app, you will see this screen. Here you only have to insert your Email and Password. Once done that, with the Submit button, you will be directed to the Homepage screen

### Profile:

[[https://i.imgur.com/Y4Mi7yd.png]]

This is the profile screen. On top left, you can have your profile picture, next to it your first and last name. It also shows information such as your statistic of auction if you are the bidder, the item you have auctioned if you are the auctioneer and also the items you have provided to the auction if you are a provider. A User can be part of all three roles.

### Create event:

[[https://i.imgur.com/FP8cbrK.png]]

In this screen, you will be able to create an event. You have to fill in the event name the auction time and also the location of this event. You have to select one of the three possible choices in the Auction type list, which are English Auction, Dutch Auction and Combinatorial Auction. From the Category, you can select which type of auction your event will be, whether it is a fish auction, an art auction, or it can also be others if your auction is not in the provided list.
Once done, you can click the button Save on top right and you will be led to the create auction screen.

### Create auction:

[[https://i.imgur.com/TuPpLUw.png]]

This is the create auction screen seen by the provider. In order to create an auction, the provider has to insert an Item Name, and then a photo of the item he/she is auctioning.

### View event:

[[https://i.imgur.com/QXrLs9F.png]]

This is the screen of event which can be seen by the auctioner. Once a new auction arrives, he will be able to select whether to accept it (right button) or the decline it (left button).  Once he accepts it, he will be able to input an initial price for the item.  

[[https://i.imgur.com/MJFRHDC.png]]

This screen works both for the English Auction and the Dutch Auction. In the case of English Auction, the initial price will be the base of the auction and it will increase by every bid the bidders make and in the case of Dutch Auction, it will be the starting price, and it will drop slowly down until a bidder accepts to pay the according price for the item.

[[https://i.imgur.com/bguVtRc.png]]

Once an initial price is given, the item picture will be shown, together with the name of the item, name of the provider and the time below it. In this example, there are two items on bid, one by Erik from 1h ago and one from Erika from 2h ago. The bidder can click on any of the listed item to participate in the auction (pag. 10)

### View auction:

[[https://i.imgur.com/LqzTFDK.png]]

This is the screen of an active English Auction. The current bidding price is shown in the middle and the bidder can bid another amount to it whether by writing it in the Bid box or by using the three options below it.
Under it is the historical register of all the bids that has been done to this item.

[[https://i.imgur.com/XcmyhnE.png]]

This is another example of view auction screen and it is for the Dutch Auction. Here, instead of bidders bidding an extra amount, the initial price will start dropping by a certain amount of time once the Start button is pressed.

###View auction transaction:

[[https://i.imgur.com/yuuuWl3.png]]

This screen shows a more detailed list of all the bids that has been done to an item by all the bidders.

###Activity:

[[https://i.imgur.com/kWnJ4qj.png]]

This screen shows all the historical bid you have done during the event. Unlike the previous screen, this will only list information about your bids. 
