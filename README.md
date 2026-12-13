# Flag Quiz — Explore the World v1.0

A standalone, mobile-friendly sister game to Space Shadows. Open `index.html` in a modern browser with internet access, or publish it at the root of a GitHub Pages repository. No build step, API key or backend is required.

## Rules
- 195 country entries (193 UN member states plus the two observer states, represented by Palestine and Vatican City). Region filters use simplified geographic groupings; transcontinental Russia and Türkiye appear in both Asia and Europe.
- Real national flag artwork from Flagpedia/FlagCDN. SVG with PNG fallback; if both fail or take longer than 12 seconds, skip without an additional penalty. Runs with skipped flags are unranked.
- Tap the shuffled letter bank to fill blanks in order. Tap an entered letter to remove it. Revealed letters are locked. The last blank triggers automatic validation; there is no Check Answer button. Accented letters are normalized for an English alphabet letter bank.
- Automatic reveals: max(1, floor(number of alphabetic characters / 4)); punctuation and spaces do not count. All missing letters, including duplicates, are guaranteed in the bank.
- Practice: untimed and unranked; Easy: 60 seconds / 2 stars; Normal: 30 seconds / 3 stars; Hard: 15 seconds / 5 stars per correct flag. Countdown starts after successful image loading and stops on resolution. Navigating away pauses and saves the run.
- Five hearts, one lost per completed incorrect answer or timeout. Wrong answers allow retry within remaining time; zero hearts ends the run. Five consecutive first-try correct answers restore one heart (maximum five).
- Start with one extra letter hint; buy one for five stars (max three stored); one extra reveal per flag, no extra hints for names with three or fewer letters.
- Scores and discovery collection are stored in the current browser. Leaderboards are separated by difficulty and region, ordered by unspent stars, correct answers, and active guessing time. Not shared across devices.
- Trivia: country, capital, and a short fact or geographic region. Some capital/region labels are simplified, and disputed or multiple capitals are noted where applicable. The entire catalog's capital facts have not been independently checked against current sources.

## Deploy
Create a new public repository named `flag-quiz`, upload `index.html` to the root, and select Settings → Pages → Deploy from a branch → main / (root). The intended URL for the `crmry` account is `https://crmry.github.io/flag-quiz/` once published. This package does not publish the repository automatically.

## Sources
- https://flagpedia.net/download/api
- https://www.un.org/en/about-us/member-states
- https://www.un.org/en/about-us/non-member-states

## Validation
JavaScript syntax and Chromium DOM tests passed with mocked image loading and storage. Tested all 195 puzzles for reveal ratio and letter availability, automatic wrong and correct feedback, timer expiry, hints, resume, image failure and no runtime JS errors. Actual CDN connectivity and deployed GitHub Pages were not tested in the execution environment. Live flag images require network access.