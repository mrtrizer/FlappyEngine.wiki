I can create additional scenes to isolate nested elements of scrolling lists.

On scrolling list creation a new scene also will be created. All added elements will be moved to an additional scene. When scrolling I just need move scene camera. Also additional scene for scrolling list resolves problem of input passing to nested elements of scrolling list.

Profs:
```
+ Easy scrolling with camera moving
+ Easy post processing and effects
+ Easy input passing
```
Draws:
```
- Create many anonymous scenes in the scene list. Maybe it's possible to create isolated scene list?
- Can be hard to access nested elements to edit or sort them
```

Other option is using of scissor. The problem is representing of scissor in component.