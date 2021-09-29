Events let you trigger sounds and effects at certain points in an animation.

`event` also uses some inbuilt `struct`s and `enum`s, which are declared:
```rs
// A direction along an animation.
enum Direction {
    Forward, // Trigger when the animation value is increasing
    Backward, // Trigger when the animation value is decreasing
    Both // Trigger on both conditions
}
```

```rs
// An event during an animation
struct Event {
    time: num, // The normalized (0 - 1) point during the animation
    direction: Direction, //  The direction at which to trigger the event
    sounds: [str] = [], // The Wwise Events to play when the Event is triggered
    effects: [str] = [] // The effects to play when the Event is triggered
}
```