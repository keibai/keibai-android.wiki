## Table of contents

- [Daily meetings](#daily-meetings)
- [Sprint planning](#sprint-planning-meeting)
- [Sprint retrospective](#sprint-retrospective)

## Daily meetings

### Nov 07, 2017

Sprint I is officially over. Today we'll discuss about the stuff that was done well, could be improved, and things that blocked our development during the first 2 weeks (aka. the Sprint Retrospective).

We might start with the Sprint Planning of the second sprint as well, which we foresee to start as late as the 9th.

### Nov 08, 2017

We had a meeting today to discuss the main objective for the Sprint II. Final decision was to work most only on backend, Database and Servlets.

### Nov 09, 2017

We discussed about the technology that will be used for the back end part, starting this second Sprint. Product owners were inclined towards the use of Servlets and PostgreSQL, and we realized that having them build with Maven and deployed Tomcat was probably the best option. Today we'll work on the project structure. However, due to the lack of expertise with Servlets, it is possible that the database setup might have to be postponed to tomorrow.

### Nov 10, 2017

Continued the implementation and setting up Database. We defined the structure of our project and how the Database should function and keep information.

### Nov 11, 2017

Database configuration is working. Our last configuration steps are to make sure that the repository can handle new updates as well as being prepared to work us all, like we did with the Android project. Also, we'll start writing the script that will handle the creation of the very first version of database schema.

Today, we'd also like to start with the data models on Java by following the DAO design pattern.

### Nov 13, 2017

Today we'll have a look at the DAO structure we built the previous days. We believe that the current design is good but maybe it can be done better. We should also set the DAO structure as complete so as to get working with the different implementations as soon as possible.

Also, we have to work on the database scripts that can help us during the development, such a reset script for the databas since we'll be doing some initial database schema changes in the next few days.

### Nov 14, 2017

Client side has to work with the server, so before moving further we thought it was interest to see how we were going to interact with it. It is time for us to check how to retrieve data from it and parse it appropriate, as well as how to send data.

Today we're going to investigate about it, and try to reach a common API/methodology to work Server <-> Android.

### Nov 15, 2017

Our Java has to deal with SQL. Today we'll come up with a solution to work with it the cleanest way possible. Preferably, without having to mix SQL with our controllers and server logic.

### Nov 16, 2017

When we started working with DAOs we realized that visually testing them (i.e. Postman) wasn't a good solution, and that it wouldn't scale. That's why today we'll work on the setup of the tests so that we can get a robust system that works well.

### Nov 17, 2017

User is the first model that should be implemented. That is why today we'll work with it, implementing its own Model, SQL Data Model and its own endpoint.

### Nov 18, 2017

We're going to start implementing our first set of tests. This time, for the User model. We might also modify a bit the structure.

### Nov 20, 2017

Models have to be exported in JSON. So far, the solution we had up until now worked, but it was a little cumbersome. Today we'll think of an alternative way to get `gson` library working hand to hand with our models and DAO.

In the second place, sign up should be set as complete as of today.

### Nov 21, 2017

Yesterday we finished some database integration tests. Nevertheless, we realized that we should preform some changes to the DAO in order to simplify the development of the servlets.

Therefore, today we will start to adapting the implemented tests to the new changes, and also we will try to find if there is an easy way to test the servlets. Also, we will work in the sign in.

### Nov 22, 2017

A lot more tests have be written to be have all the current functionality tested. While we'll try to have some functionality completed today we'll focus mostly on tests of everything that has been implemented up until now.

### Nov 23, 2017

We've noticed that tests are very repetitive, so we'll work on abstracting some of the tests logic today, as well as doing some more tests.

We're thinking of creating stubs for the most common Servlet methods, such as the ones which send in params, body, and other types of data, and responses.

### Nov 24, 2017

Account creation and signing is working. However, before working on the authentication on the Android side we have to have the signed in user recognition and also signing out.

Parallelly, we'll be working on the creating of new events.

### Nov 25, 2017

The creation of the events if done, but we need to retrieve them somehow, which is what we'll be working on today. We'll also start with the auction entities and bids.

### Nov 26, 2017

Auction and bids are halfway done. We'll try to get them finished today.

### Nov 27, 2017

Sprint is ending today. We've noticed a few bugs on the server side of the application, as well as with the automatic deployment. For example, we've noticed that in some cases we're not properly validating foreign keys and body.

When it comes to Travis, it might have an outdated context.xml. While we are not 100% sure about it, we'll investigate it.

At the end of the day, we'll create new releases for both our backend and Android application.

## Sprint Planning Meeting

The focus of this sprint will be set onto the server setup. That is, the very basic boilerplate for development, with the PostgreSQL setup, and a minimal server deployment setup onto a cloud server.

Authentication aims to be our secondary objective for the next two weeks.

## Sprint retrospective

After the three weeks of this sprint we have been able to setup the server and the database, and implement most of the servlets that we will need for out application.  Also, because we know that the server is a critical part, we have performed unit and integration tests for the most important parts of it.

Despite of the fact that we have mainly focused on the server part, this has not been seen as a problem from the client point of view, as they have understood that a server in an advanced development state can contribute to an easier and more comfortable development process of the Android application in the next sprints.

Following this reasoning, for the next sprint we will focus almost completely on the Android application, performing only the minimum necessary changes in the server side.
