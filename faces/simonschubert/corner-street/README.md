# corner-street

A tiny isometric street corner as your home screen. It builds itself up house by house when you arrive.

- **The light** follows your day, from the real sunrise to the real sunset: shadows turn, the sky changes color, and the
  windows come on one after another. Late at night most of them are dark again.
- **The sign on the roof** is the clock, with the date and the temperature above it. Tap it and a whole day runs over the
  street.
- **The tram** is on its way to your next event. An hour and a half before, its nose shows at the edge of the block; when
  the event starts, it's at the stop.
- **The station under the street** has a departures board with your next three events. Tap one to open it.
- **The mail room** beside it keeps your three latest messages in its pigeonholes. Tap one to open it. On the street,
  parcels pile up at the letter box, one for each notification, up to five.
- **The music cellar** has the song on its sign and three lit buttons: back, play, next. A busker stands at the corner
  above while there's music.
- **The glass water tower** is the battery, with the number on a plate below it.
- **The five shops** are your most used apps. Hold one for its app info.
- **The weather** reaches the street: rain darkens it, snow settles on the roofs, fog fills it from below. Below the
  street it stays dry. Drops, flakes and the busker's notes move for ten seconds after you arrive, then stop to save the
  battery.
- On its side the phone lifts the street off and shows the rooms beside it.

Messages and music need notification access, which a tap on the first letter asks for. The calendar is asked for by a tap
on the departures board. The weather and the sun's times come from [wttr.in](https://wttr.in), which guesses the place
from your internet address, so a VPN moves them. The colors stay the same whatever the theme. The light is a shader,
which needs Android 13; on older phones the block can't be drawn.

The app drawer to go with it is the `corner-street` panel.

## Credits

The block is an original, drawn by a small renderer written for it: true 2:1 isometric, with real cast shadows. Claude
helped write it. Fonts: Rubik (Hubert and Fischer, Meir Sadan, Cyreal) and Sofia Sans Condensed (Lettersoup), under
the SIL Open Font License.
