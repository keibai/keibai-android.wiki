# Sprint I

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
