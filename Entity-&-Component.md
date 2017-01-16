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

There two way of component managment:

1. You can access to only one component of the entity using component<ComponentT>(). If component was not created before, new component will be created and initialized automaticaly.
```
entity->component<TestComponent>()->exampleMethod();
```

2. You also can manage components manually to control count of connected components. Use createComponent<ComponentT>() to create components (multiple components supported) and components<ComponentT>() to access components and check existing of particular components;
```
entity->createComponent<TestComponent>();
entity->createComponent<TestComponent>();
if (!entity->components<TestComponent>().empty())
    ...
for (auto& component = entity->components())
    ...
```