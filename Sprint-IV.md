## Table of contents

- [Daily meetings](#daily-meetings)
- [Sprint planning](#sprint-planning-meeting)

## Daily meetings

### Dec 13, 2017

New sprint has just started. Today we'll be deciding the work that we'll be doing in this sprint. We'll invest the most time into deciding each of the new tasks that each member has to do now, so as to make sure to have a complete application by the end of the sprint.

### Dec 14, 2017

Today we will create the kanban and the issues of our project. Although we have a lot of time for this Sprint, we also have a lot of work to do as we have seen yesterday. Once all issues have been decided, we will also set our priorities on the most important ones.

### Dec 15, 2017

English auctions have to be closed at some point in time. We'll do some research on how to do that server side (by doing some sort of timestamp saving, signals, etc.). After an auction has been closed it should notify the clients that are participating in the event.

### Dec 16, 2017

Today we will be doing the calculation of Cost and Profit of our project by taking in to account all the factors such as hardware, software license, marketing, user, etc.

### Dec 18, 2017

Today we'll get started with websockets on the server side. Websockets will handle our bids, but first we need to do some general setup so as to be able to authenticate and send / receive requests.

Parallely, we'll start researching about interface and Android built-in components.

### Jan 2, 2018

We will mainly focus on interface modification today. To start off, we will be changing Home Screen (there is a whole blank space that needs to be edited), Profile Screen (trying to display the information using a strict format) and maybe some change to colors (we want to follow the color of our logo, which is orange) and also the English Auction interface (adding a scrollbar, etc).

### Jan 3, 2018

Today we will try to implement the English auction using WebSocket, which we have been investigating and testing out during the past weeks. Due to some possible changes on the English Auction, the changes to its interface will be postponed until the finish of its implementation.

### Jan 4, 2018

We will start with combinatorial auctions. First of all, we need to search an Integer Linear Programming solver that can be installed using Maven to simplify our deployment to Heroku. Also, we have to represent combinatorial auctions into a linear program mathematical model that the solver will solve. Also, we will continue with the WebSocket implementation, this time focusing more on the client.

### Jan 5, 2018

After several hours of searching, yesterday we finally found the solver that we will use to solve combinatorial auctions. Today we will study how to represent out mathematical model using the solver syntax. WebSocket implementation is in progress, and we will start the implementation of some mocks to test them on the server.

### Jan 6, 2018

Today we will finish the implementation of WebSockets tests. Also, we will continue with the design of English auction layout and start the combinatorial bidding layout and its client implementation.

### Jan 7, 2018

Bidding through WebSockets was finished late yesterday. We will be merging them today, and getting them ready on the client. It will be mostly a integration work today because we have it pretty much ready on both sides (server and client), and also the interface, but they have to be coupled with the right calls.

Interface-wise, we will also be improving mostly bid related layouts today.

## Sprint Planning Meeting

In the previous Sprint, we finished most of the interaction client <-> server. We are now able to authenticate, create new events and auctions, add new credit and retrieve some information about the user activity.

What's left to do, and should be done in this fourth sprint is:

1. The bidding part:

It comprises the whole bidding panel. Layout was pretty much done in the first sprint, but that is not the case with the interaction with the server. Also, we want to make it possible to bid in real time, possibly with WebSockets. That is expected to take a considerable amount of time in this sprint because of the WebSockets setup, its server side end points and the bidding strategies that event owner will be able to choose for their auctions.

2. The interface:

While the Android layouts are operative, we are barely using Android Material design components. As an Android application, we believe we should try to make it as material as possible, or at least, have some decent design on which the users can feel comfortable to bid with. It should be as user-friendly as possible.