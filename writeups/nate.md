What changed from the spec and why?
From the original spec, we changed quite a bit. We added some new features, such as the History option to check past seated tables. We also used GridPrinter to polish our console messages. In the spec, ConsoleView hears events, but we changed it so that the WaitlistController is the only listener, which helps feed it into History. Another change is moving the ticket ID into a private entry to keep it separate from the party and make it a Waitlist domain.

What does “separation of concerns” mean to you after this project?
I originally thought it mainly meant keeping your code in its own specific classes to do their part, but now I'm thinking more that it’s about using certain classes to make others work in unique ways together rather than just a simple this talks to this.

Where did keeping the model and view apart pay off?
It made adding history super easy since we could just add 4 lines of code to Waitlist to listen and call a line on an event. 

What did adding your D4 feature reveal about your design?
It revealed we did a good job with our separation of concerns, and by making some changes early to ensure the queue was reusable, it ended up being much easier than if we had to change our infrastructure early.

Where did MVC feel like overhead, and how did you handle it?
It felt pretty heavy, with parts like how Waitlist is the only class to touch the queue, so things like isEmpty() delegate to the queue. To handle problems like this, we used callbacks and generics instead of returning just lists and writing one method per prompt. 

How did your approach to using GenAI shift across all three projects?
My approach changed, as I originally used it more mostly outlines and bug-testing but these projects go me to apply it in different ways to my code. I found using it for tests can be very helpful, as it can check to ensure your tests meet all the different checks and nothing is left untested. I also found that using it for simplicity or code infrastructure helps greatly, as it helps with the big picture and asking if this way would work best down the line while working on the project.
