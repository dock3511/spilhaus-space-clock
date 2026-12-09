---
name: spilhaus-space-clock
description: >
  Shows and explains a Spilhaus space clock for a chosen place and time:
  sun, moon, stars, calendar, sidereal time, civil time, world solar time,
  and semi-diurnal tides. Use when someone asks for a space clock, Spilhaus
  clock, sky time, solar time, the moon's place, star time, or the tide at
  a port.
---

# Spilhaus Space Clock

The clock is the web app in `src/web`. Open `index.html` from a local web server, or the public clock at https://observatarium.com/spilhaus-space-clock/. Read the dials and the fifteen readings from the clock. Do not invent altitudes, rise times, or tide times.

## The three dials

- The large dial is the sky at the chosen place. North is at the top in the northern hemisphere, and the south celestial pole is at the center in the southern hemisphere. East is on the right. The sky turns counter-clockwise. The gold line is the sun. The ivory ring is the calendar. The blue arrow is sidereal time. HIGH marks the meridian: a body there is at its highest, and the sun is there at apparent noon.
- The lower-left dial is civil time at the place, including daylight saving.
- The lower-right dial is solar time around the world. Noon sits at the subsolar longitude. City names appear only when that dial is enlarged.

## How to use it

Set the place, or set latitude and longitude for a place that is not listed. Set a date and time when the question is not about now. The tide lag is the establishment of the port, from 6 hours before the moon to 12 hours after. Arrow keys move the time: Shift is one day, Option is one minute, and Escape returns to now. Scrolling and dragging change the size and position of the picture, not the time. Double-click fits the whole clock.

Answer from the readings under the dials. Name the place, whether the time is now or a chosen moment, and whether a tide time includes a lag.
