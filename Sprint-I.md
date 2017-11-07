## Table of contents

- [Daily meetings](#daily-meetings)
- [Sprint planning](#sprint-planning-meeting)
  - [Mockups and Navigation](#mockups-and-navigation)
  - [Data models](#data-models)
- [Sprint retrospective](#sprint-retrospective)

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

### Oct 31, 2017

When it comes to the server side, our client wants us to work with servlets and PostgreSQL. Today we'll have a look at how at how we can have this setup ready on IntelliJ, and a possible autodeployment with Travis onto Heroku.

### Nov 01, 2017

We are not done with servlets setup yet. Apparently it was a lot more work than we expected at first, especially considering that it had to work with a database.

However, we got a last-minute notification that we had to focus on the Android layouts first. That is, each of the screens that take part into our application. So we are switching our focus onto Android for now, and at least until the end of the sprint.

Today we are looking forward to have Travis CI ready for our Android project. We want it to build our latest versions of the application, as well as to check that everything's fine on every commit.

### Nov 02, 2017

Travis CI is ready. We have to start working on the layouts now. We expect the first screens to take us longer, since we are also planning to get the bases of the Android project ready.

### Nov 03, 2017

Progress is being made. We have a fancy home page with a toolbar and bottom bar as well as our very first fragments.

Today we'll keep on working with the rest of the layouts missing. There is a lot of work to do still, but the pace is good.

### Nov 04, 2017

We are already working on the events layouts. Today's goal is to reach auction ones so that we auction's is our only task left for tomorrow.

### Nov 05, 2017

Yesterday we got project manager's feedback. We are doing well but some documentation was left to be uploaded onto the wiki pages. We will be working on this today.

Also, we have to finish few auction layouts that are left, as we expected, and we should be ready to go.

### Nov 06, 2017

Today we will close the first sprint. Yesterday we finished the last layouts and today we will work on some documentation stuff, such as the README and the LICENSE.

## Sprint Planning Meeting

The first sprint will be mostly dedicated to the set up, of preferably both the client side (Android) and the server side (Java servlets).

This includes the definition of the early requirements, mockups and navigation throughout the different parts of the application and data models.

When it comes to coding, it is about constructing a boilerplate were to start from, defining a coding style that will be used throughout the application, a folder structure to be used and writing the basics of the client's applications based on the requirements we gather.

### Mockups and Navigation

#### Homepage

![Home screen](https://i.imgur.com/isgFjX6.png)

This is the screen of the homepage. You will arrive at this screen once you have signed up.

Navigations:

| Item      | Description          |
| -------   | ------------------   |
| Search    | Search for an event. |
| [New](#create-event)       | Create a new event.  |
| Add       | Add credits to your account. Credits are the currency we use to bid for goods. |

Starting from left to right for the bottom navigation bar icons:

| Icon        | Action             |
| ----------  | ------------------ |
| [Homepage](#homepage)    | Go to Homepage     |
| Active events | View active events |
| [Activity](#activity)    | View recent account activity |
| [Profile](#profile)     | View your user profile |

#### Sign Up

![Sign up screen](https://i.imgur.com/PlcKcSx.png)

This is the screen of sign up page which you will arrive at the first time you open the application. In order to register, you have to fill in all the fields as indicated and then press the button submit. Once done that, you will arrive at the [Homepage screen](#homepage).

#### Sign In:

![Sign in screen](https://i.imgur.com/JEbWdyN.png)

This is the Sign In Screen. Once you have signed up, the next time you open the app, you will see this screen. Here you only have to insert your Email and Password. Once done that, with the Submit button, you will be directed to the [Homepage screen](#homepage).

#### Profile:

![Profile screen](https://i.imgur.com/a5Y5DSu.png)

This is the profile screen. On the top left, you have your profile picture, next to it your first and last name. It also shows information such as your statistic of auction if you are the bidder, the item you have auctioned if you are the auctioneer and also the items you have provided to the auction if you are a provider. A user can be part of all three roles.

#### Create event:

![Create event screen](https://i.imgur.com/w6yxnMz.png)

In this screen, you will be able to create an event. You have to fill in the event name the auction time and also the location of this event. You have to select one of the three possible choices in the Auction type list, which are English Auction, Dutch Auction and Combinatorial Auction. From the Category, you can select which type of auction your event will be, whether it is a fish auction, an art auction, or it can also be others if your auction is not in the provided list.
Once done, you can click the button Save on top right and you will be led to the [Create Auction screen](#create-auction).

#### Create auction:

![Create auction screen](https://i.imgur.com/ehNEZp1.png)

This is the create auction screen seen by the provider. In order to create an auction, the provider has to insert an Item Name, and then a photo of the item he/she is auctioning.

#### View event:

![View event (auctioneer) screen](https://i.imgur.com/SWD8Ipz.png)

This is the screen of the event which can be seen by the auctioneer. Once a new auction arrives, he will be able to select whether to accept it (right button) or the decline it (left button). When he accepts it, he will be able to input an initial price for the item.  

![View event (bidders) screen](https://i.imgur.com/UsTespg.png)

A similar interface is shown rest of the users who are checking the event.

This screen works both for the English Auction and the Dutch Auction. In the case of English Auction, the initial price will be the base of the auction and it will increase by every bid the bidders make and in the case of Dutch Auction, it will be the starting price, and it will drop slowly down until a bidder accepts to pay the according price for the item.

![View active (with an active auction) screen](https://i.imgur.com/QiEdxwv.png)

Once an initial price is given and the auction has been started, the item will be highlighted (like in the picture above), together with the name of the item, name of the provider and the time below it. In this example, there are two items on bid, one by Erik from 1h ago and one from Erika from 2h ago. The bidder can click on any of the listed item to [participate in the auction](#view-auction).

#### View auction:

![View auction screen](https://i.imgur.com/3VRoCcs.png)

This is the screen of an active English Auction. The current bidding price is shown in the middle and the bidder can bid another amount to it whether by writing it in the Bid box or by using the three options below it.

Under it is the historical register of all the bids that has been done to this item.

![View auction screen (before the auction has started)](https://i.imgur.com/dgF4vOJ.png)

The image above shows the interface that will be shown prior starting the auction to the auctioneer.

#### View auction transaction:

![View auction transactions screen](https://i.imgur.com/bUIbs9y.png)

This screen shows a more detailed list of all the bids that have been done to an item by all the bidders.

#### Activity:

![Activity screen](https://i.imgur.com/KSOtJX4.png)

This screen shows all the historical bid you have done during the event. Unlike the previous screen, this will only list information about your bids. 

### Data models

**User**
* id: int
* name: string
* lastName: string
* password: string
* email: string
* country: string
* city: string
* address: string
* zipCode: string
* credit: float
* createdAt: Date
* updatedAt: Date

**Event**
* id: int
* name: string
* owner: User
* auctionType: EventType
* auctionTime: int (seconds)
* category: Category
* location: string
* createdAt: Date
* updatedAt: Date

**AuctionType (ENGLISH, DUTCH, COMBINATORIAL)**
* id: int
* name: string

**Category (ART, FISH…)**
* id: int
* name: string

**Auction**
* id: int
* name: string
* owner: (FK: User ID) (Provider)
* event: (FK: Event ID)
* startingPrice: Float
* price: float
* winner:(FK: User ID)] (bidder)
* status: AuctionStatus
* startTime: Date
* isValid: boolean

**Good**
* id: int
* name: string
* image: blob
* auction: Auction ID

**AuctionStatus**
* OPEN, CLOSED, IN_PROGRESS

**Bid**
* owner: int (FK: User ID) Bidder
* auction: int (FK: Auction ID)
* amount: float
* createdAt: Date

![UML diagram](https://i.imgur.com/oe9LyQb.png)

## Sprint Retrospective

Overall, the feedback that we got from the product owners was positive. The application structure was as good as they expected and the current displayed data was alright, albeit incomplete. Nevertheless, they understood that we are in the very early stages of the product, and that there's a lot of content and logic missing.

They had a few suggestions in regard of the current content and design application:

* They found the main menu unclear and plain, specially when it comes to the creation of the events. They weren't able to figure out what the button meant at first.
* The first toolbar icon in the profile page should lead to editing profile, instead of creating a new event.
* The addition of money into the account should be simulated, at least until we get a 3rd party service integrated into the application.
* It should be clear what happens after the auction is finished. This is something that we hadn't thought up until now.

When it comes to the Agile methodology and our team, we believe that the work distribution was fair. However, we noticed on the Burndown chart that most of the work was completed in the last minute, which is something that we have to fix in the upcoming sprints. We think that, in part, it was because we had the work divided in big chunks, which didn't end up being closed until the last weekend. The second reason was the changes in priorities in the middle of the sprint by the product owners, that ended up changing our initial planning.