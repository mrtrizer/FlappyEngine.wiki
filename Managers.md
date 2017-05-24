I'm just writing down the ideas I came to tomorrow morning.
I found an analogy for the idea of Entity-Component-Manager(don't confuse with System) architecture.
Let's suppose, all population of the object hierarchy are Entities and Components. Entities are objects itself, and components just assigned to them. Managers inherit Components and represent extended functionality.

The general idea is: 

Let's suppose there are Programmers(Components) and Managers(Managers) in some company. All they separated by different departments, teems, projects and so on (Entities). If you add a Manager to the top of the department all the rest employees in this subtree get a notification "You have a new boss!". Also, when the new programmer was employed by and assigned to some team, he(or she) will get a list of all the Managers above him. When the employee is fired, all the Managers will say him "Bye bye!", the employee will erase his private files from the computer, will take his things and go away. But, the programmer can adopt to current situation easily. He can find another job, adopt to new environment, install his favorite games on new computer, download all videos he haven't managed to watch working for previous company and continue. He no need to be killed after retirement, he don't depend from Managers in previous company and any previous environment. 

That's the idea: Component is independent thing, it can adopt to different situation. It just cease his work if the manager is removed or when it's removed itself. All this reactions are possible if the component get events regardless of was it added to hierarchy or manager was added to the top of the hierarchy.

First times I tried to implement this without introducing of Managers with only using of Etity-Component hierarchy. But it was harder to understand this architecture. Finally I've decided to distinct Managers from Components to point on their different purposes.