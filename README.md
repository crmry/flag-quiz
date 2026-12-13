# Flag Quiz v1.4 — Hangman-style flag recognition

Play: https://crmry.github.io/flag-quiz/

- 195 national flag entries, with region filters and real flag artwork from Flagcdn/Flagpedia.
- Tap any A–Z letter. Correct guesses reveal all matching positions; wrong guesses cost one of five hearts. Revealed letters stay visible. Each key can be guessed once per flag.
- Initial reveal: one letter position per three letters, rounded up, with at least two for names of four or more letters and one for shorter names. One free extra reveal per run; further reveals cost five stars each, maximum three extra reveals per flag. Names of three letters or fewer cannot use extra hints.
- Skip flag costs one star, preserves hearts, resets streak and moves immediately to the next flag (free in Practice). Give up reveals the answer and costs one heart. Timeout also costs one heart. No automatic advancement.
- Easy 60s/2 stars, normal 30s/3 stars, hard 15s/5 stars; untimed practice is unranked. Five flags solved without wrong guesses restore one heart. Countdown starts after flag loads and pauses when the game is hidden.
- Local leaderboard and saved runs use a new namespace so v1.3 scores and saves carry forward; older rule versions remain separate. Existing flag collection carries over. Old saves are not deleted.
- GitHub Pages: main / root. No installation or backend required; flag artwork needs an internet connection.
