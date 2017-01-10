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