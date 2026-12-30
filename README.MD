# Overhaulded Task Switcher  

A modern, fluid and highly visual replacement for the native Windows Alt+Tab experience.
  
Built from scratch in native C++ as a project to explore Windows APIs, graphics, animation systems and desktop customization. You can also see the original [GITHUB REPOSITORY](https://github.com/IMiloDev/OverhauldedWin) to send me issues.  

## Screenshot 
![OverhauldedWin Task Switcher](https://raw.githubusercontent.com/IMiloDev/OverhauldedWin/main/assets/icons/reallayout.png)

Overhaulded also aims to remain visually distinct from other Windows task-switcher projects while exploring its own interaction and visual language.
 
## Design 

Overhaulded focuses on a dark, minimal interface inspired by modern desktop UI design while keeping the selector feeling native to Windows.

The visual system uses a Black Obsidian surface with:

- Rounded cards
- Subtle downward shadows
- Content-based illumination
- Soft depth separation
- Smooth transitions
- A fixed central visualizer

The central visualizer remains fixed while the cards move through the carousel, creating the impression of navigating through a physical stack of windows rather than moving the entire interface.

## Controls

| Shortcut                                     | Action                        |
| -------------------------------------------- | ----------------------------- |
| `Alt + Tab`                                  | Move to the next window       |
| `Alt + Shift + Tab`                          | Move to the previous window   |
| `AltGr + Tab`                                | Move to the next window       |
| `Alt + Tab` + release `Alt`                  | Activate the selected window  |
| `Alt + Tab` + arrows                         | Navigate through the selector |
| `AltGr + Tab` + arrows                       | Navigate through the selector |

### You can also see [how the animations work](https://github.com/IMiloDev/OverhauldedWin/blob/main/ANIMATION.MD).

## What's New in 1.4.0

- **New Grid design:** the panel resizes to its content, with narrower cards that fit the previews.
- **Selection frame:** it moves between cards with its own animation, instead of enlarging the card.
- **Mouse hover:** pointing at a card in Grid selects it.
- **Smoother closing:** a closed window fades out and the other cards rearrange.
- **Performance:** cached shadows, layered window presentation and adaptive frame rate under load.
- **Smaller Carousel:** 89% of its previous size.
- **Cleaner settings:** only the options for the chosen layout are shown (Windhawk 2.0).


## Compatibility

Overhaulded is currently designed specifically *for Windows 11.*

The project is still under active development, so behavior may vary depending on:

- Display scaling
- Multiple-monitor configurations
- Windows configuration
- Application window types
- Other Alt+Tab/task-switcher modifications

Running multiple applications that replace the native Windows task switcher at the same time may cause conflicts.

## License

This project is licensed under the [MIT License](https://github.com/IMiloDev/OverhauldedWin/blob/main/LICENSE).

---

THANKS FOR EVERYONE.

![OverhauldedWin Task Switcher](https://raw.githubusercontent.com/IMiloDev/OverhauldedWin/main/assets/animations/preview.gif)
