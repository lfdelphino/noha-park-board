# Noha Wait Times

Live wait times for the Orlando theme parks (Disney and Universal), laid out for a 32" TV mounted vertically. Two parks per screen, each with a photo banner, changing every 15 seconds with an animated transition, and the time, date and Orlando weather at the top.

- Page: https://lfdelphino.github.io/noha-park-board/
- Data: [ThemeParks.wiki](https://themeparks.wiki) (wait times, park hours, shows) and [Open-Meteo](https://open-meteo.com) (weather). Both are free and need no key.

## Options (add to the address)

- `?rotate=90` / `270` / `0` / `180` turns the board. Without it, a landscape screen is turned 90°. Tapping the Noha logo (or pressing R) changes it, and the choice is remembered.
- `?parks=mk,usf,epcot,ioa,hs,epic,ak` picks which parks to show.
- `?dwell=15` sets the seconds per screen.

## Remote / keyboard

Arrows: previous/next screen. Select or play/pause: pause. R: turn the board.

## Staying awake

The page asks the browser for a screen wake lock and also plays a tiny black, silent video (`docs/awake.mp4`, with `awake.webm` as a fallback) in a loop behind the board, because most TVs and sticks don't go to sleep while a video is playing. The video starts muted; the first press on the remote (or a click) turns its silent sound on, which holds the screen on devices that ignore muted video. The mouse pointer hides after 3 seconds without moving.

## Photo credits

All photos are freely licensed and were resized for the banners.

| Park | Photo | Author | License |
|---|---|---|---|
| Magic Kingdom | [Cinderella's Castle at Night](https://commons.wikimedia.org/wiki/File:Cinderella%27s_Castle_at_Night.jpg) | Dancorona21 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| EPCOT | [Spaceship Earth at night](https://commons.wikimedia.org/wiki/File:Spaceship_Earth_at_night.jpg) | Benjamin D. Esham | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Animal Kingdom | [Tree of Life](https://commons.wikimedia.org/wiki/File:Tree_of_Life_(49560198253).jpg) | Eden, Janine and Jim | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |
| Hollywood Studios | [Tower of Terror](https://www.flickr.com/photos/54549113@N00/36082020781) | Haydn Blackey | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) |
| Universal Studios | [Universal globe](https://www.flickr.com/photos/113086034@N04/16322716919) | Chad Sparkes | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |
| Islands of Adventure | [Hogwarts castle](https://www.flickr.com/photos/39348621@N00/6402945529) | mabecerra | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |
| Epic Universe | [Chronos Tower](https://commons.wikimedia.org/wiki/File:Chronos_Tower_Front_Epic_Universe.jpg) | Gfgbeach | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
