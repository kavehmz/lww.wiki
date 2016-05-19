I started working on this problem on a Friday evening.

First step was preparing the environment setup like travis to make sure in next steps I can focus on writing my tests and code.

Design decisions were simple. It needed an underlying to save data in a specific way (TimedSet) and logic above it to use them (LWW). There was no reason for those two parts to be strongly coupled. So TimedSet defined the interface required for the underlying and that was all LWW could care about.

I choose Go as I am finding it a productive tool to implement code nowadays. Tests, coding and some documentation along the way took few hours.

Completing documentation as usual took almost the same amount of time as coding. Programming people to understand the concept and way of the tool is a challenge of its own and needs some thought.

Result is in the repo. There are branches and pull-requests to show the progress.

## master
This branch has the final solution all merged. It makes it easier for review as sites like godoc.org or go-report use the master branch by default.

## base
Is a start point branch. This exists only to create pull-request that show the progress.

## basic
This branch has the basic implementation that has only Init, Add and Remove.

https://github.com/kavehmz/crdt/pull/8

## extended
This branch adds Exits and List functionalities to LWW.

https://github.com/kavehmz/crdt/pull/6

## redis
This branch adds a new TimedSet underlying that uses redis.

https://github.com/kavehmz/crdt/pull/10

All changes have 100% coverage, tests passing and documents included.
 

Note 0: I will rename this repo from crdt to lww.

Note 1: I am cleaning the code from time to time when I find free time. Main point is making creation of new underlying sets as easy and as independent from lww package as possible.

Note 2: I was able to complete the [QSet](https://github.com/kavehmz/qset).

QSet is mixing two concept of fast Maps (fast results) and Redis Persistence (saving data and updating Maps using Pub/Sub of Redis). It has its own docs if you want to check.

Qset show how design decouples the LWW from underlying sets implementation and that helps to focus on developing new types of set without distraction of LWW functionality.