Interactions are one of the most important parts of ModelBehaviors.

They are also one of the most complex parts.

`interaction` uses multiple inbuilt `enum`s, all of which are defined here:
```rs
// An enum that defines a mouse event.
enum MouseEvent {
    RightSingle, // Single click with the right mouse button
    MiddleSingle, // Single click with the middle mouse button
    LeftSingle, // Single click with the left mouse button
    RightDouble, // Double click with the right mouse button
    MiddleDouble, // Double click with the middle mouse button
    LeftDouble, // Double click with the left mouse button
    RightDrag, // Right mouse button held down
    MiddleDrag, // Middle mouse button held down
    LeftDrag, // Left mouse button held down
    RightRelease, // Right mouse button released
    MiddleRelease, // Middle mouse button released
    LeftRelease, // Left mouse button released
    Lock, // Control locked in lock mode
    Unlock, // Control unlocked in lock mode
    Move, // Mouse moved
    Leave, // Mouse stopped hovering over the component
    WheelUp, // Wheel moved up
    WheelDown // Wheel moved down
}
```

```rs
// A cursor that the simulator can display
enum Cursor {
    None,
    UpArrow,
    DownArrow,
    LeftArrow,
    RightArrow,
    Hand,
    Crosshair,
    Grab,
    GrabOpen,
    TurnLeft,
    TurnRight,
    TurnLeftSmall,
    TurnRightSmall,
    TurnLeftUpsideDown,
    TurnRightUpsideDown
    UpDownArrows,
    LeftRightArrows,
    DiagonalArrows
}
```

```rs
// An enum that defines a part of the interaction hitbox.
enum Hitbox {
    Left, // The left side of the hitbox
    Right, // The right side of the hitbox
    Up, // The top of the hitbox
    Down, // The bottom of the hitbox
    Center // The center of the hitbox
}
```



You can create an `interaction` like:
```rs
interaction {
    legacy_cursors: <expr>,
    lock_cursors: <expr>,
    legacy_events: <expr>,
    lock_events: <expr>,
    legacy_callback: <expr>,
    lock_callback: <expr>,
    tooltip_title: <expr>,
    lock_tooltips: <expr>,
    can_lock: <expr>
}
// This will become:
interaction {
    legacy_cursors: Cursor.Hand,
    lock_cursors: Cursor.Hand,
    legacy_events: [MouseEvent.LeftSingle],
    lock_events: [MouseEvent.LeftSingle],
    legacy_callback: @{
        @"L:ElevatorsInvisible, Bool" = !@"L:ElevatorsInvisible, Bool"
    },
    lock_callback: @{
        @"L:ElevatorsInvisible, Bool" = !@"L:ElevatorsInvisible, Bool"
    },
    tooltip_title: @{ "Interactable Elevators" },
    lock_tooltips: ["MyInputEvent"],
    can_lock: false
}
```

This must be placed inside a component that has a node.

`legacy_cursors`: Either a single `Cursor` or a map from `Hitbox` to `Cursor` (essentially an argument with type `Cursor | [Hitbox : Cursor]`).
If a single `Cursor` is passed, it will appear whenever the mouse is hovering. If the map is passed, the cursor will change depending on where the mouse is hovering.
These are the cursors that will appear while the mouse is hovering above the component if the `Legacy` interaction mode is selected.

`lock_cursors`: The same as `legacy_cursors`. These are the cursors that will appear while the mouse is hovering above the component if the `Lock` interaction mode is selected.

`legacy_events`: An array of `MouseEvent`s (`[MouseEvent]`). These are the `MouseEvent`s on which the appropriate callback code will be called.

`lock_events`: The same as `legacy_events` but for `Lock` mode.

`legacy_callback`: The RPN code to run when in `Legacy` mode.

`lock_callback`: The RPN code to run when in `Lock` mode.

`tooltip_title`: The RPN code that will create the tooltip's title.

`lock_tooltips`: The `InputEvent`s to use as tooltips in `Lock` mode. I don't know why there are multiple.

`can_lock`: If the control can be locked or if it is just a click-based interaction (`bool`).