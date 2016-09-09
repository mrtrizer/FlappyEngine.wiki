Simplest intuitive entity initialization:

```
void MyScene::createBasket(string color, vec2 pos) {
    auto basket = EM->create();

    auto sprite = basket->add<Sprite>();
    sprite->setPath(string("atlas_baskets:") + color);
    sprite->setSize({10, 10});

    basket->add<Transform>()->setPos(vec3(pos, 0));

    basket->add<BasketCtrl>()->setColor(color);
}
```

Another way of entity initialization. Using of lambda to simulate "Pascal with":

```
void MyScene::createBasket(string color, vec2 pos) {
    EM->create([](EP e) {

        auto sprite = e->add<Sprite>();
        sprite->setPath(string("atlas_baskets:") + color);
        sprite->setSize({20, 20});

        e->add<Transform>()->setPos(vec3(pos, 0));

        e->add<BasketCtrl>()->setColor(color);
    });
}
```

About components. Why not chain?


1. You need return **this** from every setter
2. You will return different pointers from current and parent class, so, you need call setters in right order. Thus, more dumb mistakes.
3. Standard doesn't determine order of argument calculation. So, more mistakes and unpredictable behaviour.