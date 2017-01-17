## Manager lists
ManagerList class is always the top of object hierarchy. It could be several hierarchy in project, even nested in each other. ManagerList constains Managers and provides functions to search and manage them.

## Managers
Managers are kind of subsystems in object hierarchy. All rest objects in hierarchy have access to managers.
Examples of managers:
- EntityManager - contains list of entities and provides access from entities to other managers.
- RenderManager - renders entities from EntityManager
- InputManager - provides user input to other objects in hierarchy

## Entities
Entity is just a simple container for components. Entity doesn't contain buisness logic.
Every entity has an instance of EventBus used to handle incoming events from top level elements. Every connected component uses entity EventBus to emit local events to neighbour components and handle top level events.
### How to initialize
To create entity in the root:
```
auto entity = manager<EntityManager>().create();
entity->component<TestComponent>(); // Component will be initialized here
...
```
or
```
auto entity = make_shared<Entity>();
entity->component<TestComponent>(); 
...
manager<EntityManager>().add(entity); // Components will be initialized here
```

## Components in Entities
There two way of component managment:
### Work with a single component
You can access to only one component of the entity using component<ComponentT>(). If component was not created before, new component will be created and initialized automaticaly.
```
entity->component<TestComponent>()->exampleMethod();
```
### Manual work with multiple components
You also can manage components manually to control count of connected components. Use createComponent<ComponentT>() to create components (multiple components supported) and components<ComponentT>() to access components and check existing of particular components;
```
entity->createComponent<TestComponent>();
entity->createComponent<TestComponent>();
if (!entity->components<TestComponent>().empty())
    ...
for (auto& component = entity->components<TestComponent>())
    ...
```

# Component live cycle
## Constructor
Initialization of component member fields. Do not try access to entity here. In this stage component is not added to entity yet. Use constructor only for internal initialization essential way.
## Added to entity
In this stage, component already added to entity, here you get access to entity and it's parrents.
It's good place to create another components.
## Initialization
Entity is added to entity hierarchy. Here you get access to managers of your tree. It's good place to register in some managers.
## Update
The most interesting stage. You will have updates with some period and have access to whole object tree. It's good place to some values, coordinates for example.
## Deinitialization
Your subrtree is removed from main entity hierarchy. You lose access to managers. 
It's good place for unregistering from managers and other denitializations.
## Destructor
