# Mitchell's Wrapped

My Spotify Wrapped as a page you can click through, with games at the end. Enter your name, tap through my year in music, play, and open my favourite songs in your own Spotify.

**Live page:** https://fort677.github.io/Wrapped/

## What it does

- Asks for a visitor's name, then shows a tap-through story: minutes listened, a made-up "loser index", top artists, top 5 songs, genres, listening age, and the small print (sound status, listening place, first song of the year).
- A mixtape slide shows the top songs and artists on a cassette you can flip.
- A games menu at the end has:
  - **Quiz:** five questions about my Wrapped, with a roast based on the score.
  - **Tap game:** a three-lane rhythm game with a generated beat. Best score is kept on the visitor's device.
  - **Mood wheel:** spin it and get one of my songs for that mood.
  - **Taste match:** pick genres and get a compatibility score from the real overlap with mine.
  - **Your card:** an image with the visitor's name, taste match, quiz score and my number one song. It can be saved or shared.
- Some things react when you tap them.
- Three themes, switchable from the top of the page: Grunge (default, glassy), Sticker and Dusk. A visitor's choice is remembered in their browser.

## How it's built

One file, `index.html`. No build step, no dependencies, no server. Fonts load from Google Fonts and fall back to system fonts if they can't. Everything runs in the visitor's browser, so there are no shared leaderboards.

## Updating the stats

Open `index.html` and find the block at the top of the script that starts with `const WRAPPED = {`. Change the numbers, artists, songs and genres there, then save. Set `defaultTheme` to `"grunge"`, `"sticker"` or `"dusk"` to change which theme opens first.

## Putting it online

This repo is set up for GitHub Pages: **Settings → Pages → Branch: main → Save**. The link appears after a minute or two.

## Notes

- Saving a song means opening it in Spotify and tapping the heart or plus there. The page can't add songs to a visitor's library itself, because that needs the visitor to log in through a Spotify developer app.
- Spotify doesn't provide Wrapped data to developers, so the numbers are typed in by hand.
- The page can't play song clips, so the games use a generated beat instead.
