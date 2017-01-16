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
