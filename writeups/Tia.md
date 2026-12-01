Individual Reflection: Hold Your Spot

What changed from the spec, and why?
One of the biggest changes from our original specification was how we implemented the queue. Instead of creating a queue specifically for restaurant parties, 
we implemented a generic queue that could be reused for other types of data. We also moved responsibilities such as input validation and ticket ID management into the Waitlist class. 
This made more sense because the queue itself should not need to know anything about how a restaurant operates. 
Another change was removing parties by name rather than ticket ID since the console currently does not display ticket numbers.

Separation of concerns: Week 10 vs. now
My understanding of separation of concerns has changed throughout this project. It is not just about dividing a program into multiple classes but also about deciding what each class should be responsible for. 
For example, the queue should handle storing and removing elements, while the waitlist should handle restaurant-specific operations. 
Keeping these responsibilities separate makes the code easier to understand, test, and modify without unnecessarily affecting other parts of the program.

Where MVC helped
MVC helped when adding the seating history feature. Because the model already supported events and listeners, we could introduce a history component without making significant changes to the existing queue implementation. 
This showed me how separating the model, view, and controller can make adding new functionality easier without having to rewrite large portions of the program.

Where MVC got in the way
One challenge with MVC was determining where certain operations belonged. Removing a party required interaction with the user to confirm which party should be removed. 
Our implementation allowed that interaction to occur indirectly through a model operation, which went against the separation MVC was supposed to provide. 
A better approach would be to handle the confirmation through the controller and view before requesting the model to remove the selected party. 
This showed me that following an architectural pattern requires more than simply organizing classes into different categories.

How my GenAI use shifted
Generative AI was useful for reviewing our design, identifying potential problems, and finding cases that we might have overlooked. 
However, AI-generated suggestions still needed to be checked against our implementation and project requirements. One important takeaway is that AI can help with development, 
but understanding the code and verifying its behavior remain the responsibility of the developer.
