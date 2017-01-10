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


```
std::shared_ptr<Entity> MenuLayoutBuilder::build() const {

    auto layout = std::make_shared<Entity>();

    layout->addChild(SpriteBuilder(layout->managerList)
            .spritePath("img_background")
            .build()
    );

    auto button = ButtonBuilder(layout->managerList)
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