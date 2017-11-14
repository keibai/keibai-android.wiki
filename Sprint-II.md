## Table of contents

- [Daily meetings](#daily-meetings)
- [Sprint planning](#sprint-planning-meeting)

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

## Sprint Planning Meeting

The focus of this sprint will be set onto the server setup. That is, the very basic boilerplate for development, with the PostgreSQL setup, and a minimal server deployment setup onto a cloud server.

Authentication aims to be our secondary objective for the next two weeks.
