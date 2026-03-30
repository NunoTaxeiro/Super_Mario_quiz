# Super Mario Quiz!

A retro-styled, Super Mario themed trivia quiz built as a single-page web app. Test your knowledge of the Mushroom Kingdom across games, movies, characters, and trivia.

## Features

- **Three difficulty levels** — Easy (20s timer), Medium (15s), and Hard (12s)
- **45 unique questions** across four categories: Games, Movies, Characters, and Trivia
- **Timed rounds** — answer before the timer runs out or lose your streak
- **Streak & combo system** — consecutive correct answers earn bonus points, with escalating power-up tiers (On Fire, Super Star, Mega Mushroom, Invincible)
- **Time bonus** — faster answers score more points
- **Star rating** — 1 to 5 stars based on final score percentage
- **Animated UI** — floating clouds, bouncing coins, confetti on high scores, coin-collect and score pop-up effects
- **Responsive design** — works on desktop and mobile

## How to Play

1. Open `index.html` in any modern browser.
2. Select a difficulty level (Easy, Medium, or Hard).
3. Press **Let's-a Go!** to start.
4. Answer 10 randomly selected questions before time runs out.
5. Build streaks for bonus points and aim for 5 stars.

## Scoring

| Component    | Points                                          |
|--------------|------------------------------------------------|
| Correct      | 10 base points                                  |
| Streak bonus | +1 to +5 extra points (for 3+ consecutive correct answers) |
| Time bonus   | Remaining seconds (rounded up) added to score   |

Maximum possible score per game is **250** (10 questions × 25 max points).

## Tech Stack

- **HTML / CSS / JavaScript** — zero dependencies, single file
- **Google Fonts** — [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) (pixel title) and [Nunito](https://fonts.google.com/specimen/Nunito) (body text)
- Pure CSS animations (clouds, coins, confetti, transitions)

## Project Structure

```
mario-quiz/
└── index.html   # Entire application (markup, styles, and logic)
```

## Browser Support

Any modern browser that supports ES6, CSS custom properties, and CSS animations (Chrome, Firefox, Edge, Safari).

## Author

Made by **Nuno Taxeiro**
