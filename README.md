# Noha Wait Times

Live wait times for the Orlando theme parks (Disney and Universal), laid out for a 32" TV mounted vertically. Two parks per screen, each with a photo banner, changing every 15 seconds with an animated transition, and the time, date and Orlando weather at the top.

- Page: https://lfdelphino.github.io/noha-park-board/
- Data: [ThemeParks.wiki](https://themeparks.wiki) (wait times, park hours, shows) and [Open-Meteo](https://open-meteo.com) (weather). Both are free and need no key.

## Options (add to the address)

- `?rotate=90` / `270` / `0` / `180` turns the board. Without it, a landscape screen is turned 90°. Tapping the Noha logo (or pressing R) changes it, and the choice is remembered.
- `?parks=mk,usf,epcot,ioa,hs,epic,ak` picks which parks to show.
- `?dwell=15` sets the seconds per screen.
- `?per=2` sets how many parks share a screen (1 to 3).
- `?debug=1` shows a small panel with what the browser allows for staying awake.

Wait times are coloured by length: up to 20 min green, up to 40 yellow, up to 60 orange, longer red.

## Remote / keyboard

Left/right (or rewind/fast-forward): previous/next parks. Up/down: turn the board a quarter turn either way (saved in the browser). Select or play/pause: pause. R, the menu button or a tap on the Noha logo: turn the board too.

On a stick that can install apps (Fire OS, Google TV), the "Noha's Park Board" Android TV app shows the board full screen, keeps the screen on and opens it at start-up; the page sees `NohaBoard/` in the app's user agent and then skips the start card and the keep-awake video.

## Start screen

Until someone clicks or presses OK on the remote, and again whenever the page leaves full screen, a card asks (in English, Portuguese and Spanish) to click anywhere. That press puts the page in full screen and turns on the keep-awake video's sound. The page no longer reloads itself overnight, since a reload would leave full screen; after an update, reload it once and press OK.

## Staying awake

The page asks the browser for a screen wake lock and also plays a tiny black, silent video (`docs/awake.mp4`, with `awake.webm` as a fallback) in a loop behind the board, because most TVs and sticks don't go to sleep while a video is playing. It first tries to play with its (silent) sound on, which holds the screen on devices that ignore muted video; where the browser refuses sound without a press, it plays muted and turns the sound on at the first press on the remote (or a click). Add `?debug=1` to the address to see what the browser allows (wake lock, video playing, sound on). The mouse pointer hides after 3 seconds without moving.

## Photo credits

All photos are freely licensed and were resized for the banners.

| Park | Photo | Author | License |
|---|---|---|---|
| Magic Kingdom | [Cinderella's Castle at Night](https://commons.wikimedia.org/wiki/File:Cinderella%27s_Castle_at_Night.jpg) | Dancorona21 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| EPCOT | [Spaceship Earth At Night](https://www.flickr.com/photos/12508217@N08/8165661053) | Sam Howzit | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |
| Animal Kingdom | [Tree of Life](https://commons.wikimedia.org/wiki/File:Tree_of_Life_(49560198253).jpg) | Eden, Janine and Jim | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |
| Hollywood Studios | [Tower of Terror](https://www.flickr.com/photos/54549113@N00/36082020781) | Haydn Blackey | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) |
| Universal Studios | [Universal globe](https://www.flickr.com/photos/113086034@N04/16322716919) | Chad Sparkes | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |
| Islands of Adventure | [The Castle](https://www.flickr.com/photos/62232980@N05/6655015979) | Jeff Lee Photo | [CC BY-NC-SA 2.0](https://creativecommons.org/licenses/by-nc-sa/2.0/) |
| Epic Universe | [Chronos Tower](https://commons.wikimedia.org/wiki/File:Chronos_Tower_Front_Epic_Universe.jpg) | Gfgbeach | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
