### Drum Kit


## Project Overview

This is a simple interactive web-based drum kit that allows users to play different drum sounds using their mouse or keyboard. The project was a way for me to practice JavaScript and learn how to make a website more interactive rather than just displaying static content.


## Features

- Seven different playable drum sounds.
- Mouse and keyboard support.
- Visual feedback when a drum button is pressed.
- Individual images for the different drums.
- Runs directly in a web browser without requiring installation.



## Technologies Used

- **HTML:** Used to create the structure of the website and the individual drum buttons.
- **CSS:** Used to style the website, display drum images, and provide visual feedback when a button is pressed.
- **JavaScript:** Used to handle user input, play audio files, and manipulate HTML elements through the DOM.
- **GitHub Pages:** Used to host the project online.



## How It Works

The project uses JavaScript event listeners to detect when a user clicks a drum button or presses a key on their keyboard.

A switch statement determines which of the seven audio files should play based on the user's input. JavaScript's built-in Audio object is then used to play the corresponding MP3 file.

The project also uses a separate function to provide visual feedback. This function temporarily adds a CSS class to the selected drum button and removes it after 100 milliseconds.

Both keyboard and mouse inputs use the same functions, allowing users to interact with the drum kit in different ways.

## Keyboard Controls

| Key | Sound |
| --- | --- |
| W | Tom 1 |
| A | Tom 2 |
| S | Tom 3 |
| D | Tom 4 |
| J | Snare |
| K | Kick Bass |
| L | Crash |

## Project Screenshot

The screenshot below shows the final interface of the drum kit, including the seven playable drum buttons and their corresponding keyboard controls.
![Drum Kit Interface](drumkit.png)


---
**Live Link:** [https://hexogreed.github.io/Drum-Kit/](https://hexogreed.github.io/Drum-Kit/)
