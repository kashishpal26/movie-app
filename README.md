# movieapp

A simple Flutter application that displays a list of movies in a scrollable grid layout, inspired by Netflix-style cards. The app demonstrates the use of Flutter widgets, asset management, and clean project structure.

## features
Displays movies using a GridView.builder
Netflix-style movie cards with poster images
Shows movie title, genre, and IMDb-style rating
Static movie data (no backend)


## Development Journey

I started this project by creating a new Flutter app and setting up the basic folder structure.
Initially, I showed a simple list of movies using static data. After that, I moved to using a GridView to show movie cards, since it felt more suitable for a movie browsing experience.
Each movie card had written information like title, genre, rating, and poster.

One of the main challenges I faced was handling image assets in Flutter.
Like the fact that you cannot make folders inside folder in vs code annoyed me but then I went to file explorer, and made folder inside folder there.

This process helped me understand how Flutter manages assets and why proper folder structure is important.

Once the images were working correctly, I redesigned the movie cards to follow a Netflix-inspired layout.
First I tried with 4 movies then I added 2 more because 4 movies were fitting inside screen and it could not show scrolling feature. Now for viewing all 6 movies, scrolling is required.

## What I learned from this 
Using GridView for scrollable layouts
  Managing assets correctly in Flutter
  Debugging common Flutter errors
  Designing UI inspired by real-world apps
  Structuring a Flutter project properly

## Screenshots

### Home Screen
![Home Screen](screenshot1.png)

### Scroll View
![Scrollable Grid](screenshot2.png)




