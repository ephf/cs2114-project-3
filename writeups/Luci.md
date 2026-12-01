# Individual Reflection: Hold Your Spot

**Luci Dulog:** [lucidulog] | CS 2114 Project 3

## What changed from the spec, and why

Our spec had a non-generic `PartyQueue` with `remove(ticketId)`, `findByName`, and `toList`, and put ticket IDs and validation in `Party`. We built a generic `Queue<T>` with `removeIf` and `enumerate`, and moved the restaurant rules into `Waitlist`: ticket IDs live in a private `Entry`, and validation is in `addParty`. This kept the queue reusable and `Party` a plain record. The listener method also became `onWaitlistEvent`, and `WaitlistEvent` now carries the ticket ID. The console removes by name prefix instead of ticket ID because ticket numbers are not shown yet.

## Separation of concerns: Week 10 vs. now

In Week 10 I thought it meant [splitting code into classes so each file stays small]. Now I think it means each class has one reason to change, so a new feature touches one layer, not three. For example only `Waitlist` touches the queue, and `History` does not know `Waitlist` exists.

## Where MVC helped, and what the D4 feature revealed

Seating history was easy to add. It needed only the new `History` class, `WaitlistController`, and one `ConsoleView` menu line. This worked because `WaitlistEvent` and `WaitlistListener` already existed. Our old prototype used the queue directly, so nothing could listen. 

## Where MVC got in the way

The MVC got in the way when our spec removed parties by ticket ID, but the console does not show ticket numbers yet, so the controller removes by name prefix. To do that, it passes `Waitlist.removePartyIf` a predicate that asks the host y/n. That means a model call is doing user interaction, which is exactly what MVC is meant to prevent. It also skips the REMOVED event, so removed parties cannot show up in history, and answering "n" to every match prints "Cannot find a party" even though one existed. 

## How my GenAI use shifted

During the spec, our group used GenAI mostly to find holes in work we had already drafted: missing bad-input cases, gaps in the test plan, and wording. We gave it our draft plus the matching part of the assignment and asked what was missing. By the Deliverable 4 checkpoint, we were using it on code instead making sure to understand what it was giving to us. Claude reviewed our repository against the assignment and found bugs and we fixed those. Each time, I checked every suggestion against our code and tests, and rewrote what did not match what we built. Fact checking our GenAI usage was very helpful, because it often didn't do what we asked the first time or create more bugs in our code. I think my GenAI usage stayed pretty much the same. On project 1 I didn't use AI with the Scope. This changed in project 2 & 3. I also started using AI to find ideas for programs 2 & 3 because the TA's gave us more information on what was possible to build. I think that as the programs got more difficult, GenAI was really useful for finding bugs in our code. The biggest shift in my GenAI usage was when we asked it to write our tests. This became a huge time saver and also helped with finding bugs in our code early on. 
