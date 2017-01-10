**Variant 1**
Builders based on components. Build is performetd in init method.

```
void MenuLayoutBuilder::build() const {

    layout->createChild(std::make_shared<SpriteBuilder>()
        ->spritePath("img_background")
    );

    auto button = layout->createChild(std::make_shared<ButtonBuilder>()
        ->idlePath("start_btn_idle")
        ->activatedPath("start_btn_activated")
        ->pressedPath("start_btn_pressed")
        ->onClick([layout](){
            if (auto managerList = layout->managerList().lock())
                managerList->events()->post(StartButtonPressed());
        })
    );

    button->transform()->setScale(0.2f);
}
```

**Variant 2**
Builders are components again. But there are special method for building entity with builder component.
```
void MenuLayoutBuilder::build() const {

    layout->buildChild<SpriteBuilder>()
        ->spritePath("img_background")
        ->build();

    auto button = layout->buildChild<ButtonBuilder>()
        ->idlePath("start_btn_idle")
        ->activatedPath("start_btn_activated")
        ->pressedPath("start_btn_pressed")
        ->onClick([layout](){
            if (auto managerList = layout->managerList().lock())
                managerList->events()->post(StartButtonPressed());
        })
        ->build();

    button->transform()->setScale(0.2f);
}
```

**Variant 3**
Builder is a special class, which obtains manager list in constructor and returns new entity from build(). Method.
It seems to be the best variant. Because it first of all looks simple and classical, then you can create multiple entities with one builder. Also you can't access to data, which should be hidden, in the build method.
```
std::shared_ptr<Entity> MenuLayoutBuilder::build() const {

    auto layout = std::make_shared<Entity>();

    layout->addChild(SpriteBuilder(managerList())
            .spritePath("img_background")
            .build()
    );

    auto button = ButtonBuilder(managerList())
            .idlePath("start_btn_idle")
            .activatedPath("start_btn_activated")
            .pressedPath("start_btn_pressed")
            .onClick([layout](){
                if (auto managerList = layout->managerList().lock())
                    managerList->events()->post(StartButtonPressed());
            })
            .build();
    button->transform()->setScale(0.2f);
    layout->addChild(button);

    return layout;
}
```