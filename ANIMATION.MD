# YOOOO Animations
Hello, there will be how every animation in Overhauldedwin behaves, in both layouts.

Times are for **Animation speed: 100%**. A higher speed shortens them, except where marked *fixed*.

## Shared by both layouts

### Opening and closing

Set by **Background and selector animation style**. The whole selector scales and fades as one piece. 

| Cinematic | Linear | Rct | Bouncy |
|---|---|---|---|
|Grows from 86% with a slight overshoot; shrinks back with acceleration.| Grows from 92% and slows down on arrival; no overshoot.|Fades while unfolding from a horizontal line, and folds back into it. | Grows from 88% with a spring bounce. |
|![OverhauldedWin Task Switcher](https://raw.githubusercontent.com/IMiloDev/OverhauldedWin/main/assets/animations/carousel/open/dynamic.webp)|![OverhauldedWin Task Switcher](https://raw.githubusercontent.com/IMiloDev/OverhauldedWin/main/assets/animations/carousel/open/linear.webp)|![OverhauldedWin Task Switcher](https://raw.githubusercontent.com/IMiloDev/OverhauldedWin/main/assets/animations/carousel/open/rct.webp)|![OverhauldedWin Task Switcher](https://raw.githubusercontent.com/IMiloDev/OverhauldedWin/main/assets/animations/carousel/open/bouncy.webp)

### Confirming a window

With **Expand selected window** on, the selected preview grows until it covers the real window’s position, then the window is activated. It takes 200 ms (*fixed*). Minimized windows are activated directly.

### Holding Tab

The first repeat starts after 325 ms. The following steps are paced to the running animation, between 125 and 320 ms, so each one can finish before the next.

## Carousel

### Navigation

The cards slide along a curved path while the centre stays fixed. Each card changes size and position as it moves towards or away from the centre.

| Motion style | Duration | Behaviour |
|---|---|---|
| Smooth (default) | 170 ms | Eases in and out, with a 2.5% pulse as the card settles. |
| Linear | 170 ms | Constant speed, no pulse. |
| Bouncy | 200 ms | Spring movement, with a 4.5% pulse. |
|![OverhauldedWin Task Switcher](https://raw.githubusercontent.com/IMiloDev/OverhauldedWin/main/assets/animations/carousel/desplacement/smooth.webp)|

**Motion speed** changes these durations too. Pressing again mid-slide continues from the current position.

### Two or three windows

The cards stay still. The selected one grows to about 116% and the previous one returns to normal, in 190 ms (*fixed*).

### Mouse

With 4 or more windows you can drag the cards sideways; on release they snap to the nearest one. The mouse wheel moves one window at a time.

### Closing a window

The card flies up or down and fades out (360 ms). The remaining cards then slide into their new places (280 ms).

## Grid

Cards never grow. The selection is shown by a blue frame around the card, moved by the keyboard, the wheel or mouse hover. Each frame animation lasts 280 ms.

### Opening and closing

| Cinematic | Linear | Rct | Bouncy |
|---|---|---|---|
|![OverhauldedWin Task Switcher](https://raw.githubusercontent.com/IMiloDev/OverhauldedWin/main/assets/animations/grid/open/gdynamic.webp)|![OverhauldedWin Task Switcher](https://raw.githubusercontent.com/IMiloDev/OverhauldedWin/main/assets/animations/grid/open/glinear.webp)|![OverhauldedWin Task Switcher](https://raw.githubusercontent.com/IMiloDev/OverhauldedWin/main/assets/animations/grid/open/grct.webp)|![OverhauldedWin Task Switcher](https://raw.githubusercontent.com/IMiloDev/OverhauldedWin/main/assets/animations/grid/open/gbouncy.webp)|

### Same row: stretch

1. The left and right sides retract towards the top and bottom.
2. The top and bottom lines stretch to the next card: the leading end goes first and the trailing end catches up.
3. The sides grow back from those two lines and close the frame.

![OverhauldedWin Task Switcher](https://raw.githubusercontent.com/IMiloDev/OverhauldedWin/main/assets/animations/grid/desplacement.webp)

### Same column: vertical stretch

The same idea turned 90°: the left and right lines stretch up or down, and the top and bottom grow back from them.

### Diagonal: fade and emerge

Used when both row and column change, such as going from the end of one row to the start of the next.

1. The sides retract, and the frame narrows and fades out on the old card.
2. It emerges narrow on the new card, widens and closes its sides.

Changing selection mid-animation continues from what is on screen.

### Closing a window

1. The card fades out in place (360 ms) and the frame is hidden.
2. The other cards slide to their new cells while the panel resizes (280 ms).

![OverhauldedWin Task Switcher](https://raw.githubusercontent.com/IMiloDev/OverhauldedWin/main/assets/animations/grid/cut.webp)
