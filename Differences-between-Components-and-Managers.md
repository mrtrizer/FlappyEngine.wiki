I always fill a temptation to unite Components and Managers, Entity and ManagerList. Here I'll try to convince myself I'm wrong.
Main reason of distinguishing of Managers and ManagerLists and separation of independent classes is global access. For example, if entity is placed deep in EntityManagerList, it still can access to nearest Manager via ManagerList, accessed everywhere. Can I do the same thing if ManagerList is just an entity and Managers are it's components? So, may be. What if every Entity will refer to some "root" entity?



In half a year :))) 
Finally I've decided to rid off ManagerLists. Now all managers are referenced from components and added there by appropriate events. And I no need to hold all the references in one place.
Read this for understanding: [https://github.com/mrtrizer/FlappyEngine/wiki/Managers](https://github.com/mrtrizer/FlappyEngine/wiki/Managers)