# Sunlight Colour Study

The sun's colours, gathered from many places into one view, moment by moment.

The light that leaves the sun is the same white for all of us. Everything that happens to its colour happens here: miles of air, cloud, dust, the haze over a city. All of it the same sun, met differently.

Small sensors on rooftops in different parts of the world read the colour of the daylight above them. For now there is one, in London, and the days gather on the project page as cells played in step, so one morning can be watched beside another.

You already know this light. It is the cool blue of an overcast day, the warmth of low sun, falling on you while your eye quietly edits it away. Alone, each colour is almost nothing. Together, their differences make each one visible, first as days, then as places.

A work in progress.

**[8minutes20.studio/sunlight-colour-study](https://8minutes20.studio/sunlight-colour-study)**

![The colour grid: 24 mornings in London, from 12 November to 5 December 2026. Each is a horizontal gradient of the two hours at dawn, labelled with its date and the times of sunrise and sunset.](media/colour-grid-dec.jpg)

*The colour grid: one cell per day, each showing a two-hour window at dawn, with sunrise and sunset times. Here, 12 November to 5 December 2026.*

## Status

One unit is running, on a London roof, and it feeds the daily grid. It is a trial: it is not yet proven on battery and solar alone, and its power figures are estimates until it has been measured over a full run. The unit on the roof is an early build from off-the-shelf boards; the design shown below is the next one.

In progress: checking the calibration against the reference meter under real sun.

The earlier Wi-Fi units are shelved. Their story is in the [archive](docs/archive.md).

## The unit

A hand-built, solar-powered sensor in a 3D-printed housing. It measures the light itself, not the sky's appearance.

![Exploded view of the sensor unit, with numbered parts: dome, sensor board, lid, seal ring and sensor retainer; the Blues Notecard and its antenna; the sled and carrier board; three side-port sensors; the housing; and the cell cradle, battery and solar panel.](media/sensor-exploded-view-rev-f.png)

*The sensor unit, exploded. A design render, not to scale.*

- **Connection.** A Blues Notecard with a built-in global eSIM sends over the mobile network, so a unit does not depend on a Wi-Fi network being in range, and can go anywhere with a phone signal.
- **Board.** A custom board carries an ESP32-S3 microcontroller, the battery charger, a fuel gauge and solar monitoring. The unit sleeps between readings and takes a reading every minute.
- **Batched sending.** Readings are queued on the unit and sent together, filed at the time they were taken, so the radio is on briefly rather than all day.
- **Power.** A small solar panel is built into the housing, charging a 2000 mAh battery, so the whole unit goes up on a single mount.
- **Sensors.** Four OPT4048 colour sensors, read through a multiplexer: one under the dome on top, and three on side ports facing east, south and west, each behind a diffuser. An `OPT4048` has four channels (`X`, `Y`, `Z` and a clear `W`) built to match the CIE 1931 colour-matching functions directly, so a reading converts straight to CIE `x, y` chromaticity and lux with no lookup table in between.

## Why four sensors, and how they blend

A dome reads the sky well when the sun is high, and badly when it is low. A flat, upward-facing surface is lit by the sun in proportion to the sine of its elevation: about 9% of the full beam at 5 degrees. So at dawn and dusk the dome mostly sees blue-grey sky, while the warm colour of the sun itself falls on the sides of the unit. For a project about the colour of sunlight, those are the moments that matter most.

The three side sensors each face a compass direction behind a flat diffuser and a small visor, and see the low sun that the dome cannot. East and west cover sunrise and sunset. South is there for winter: the sun stays low and sits in the south all day, and at 51°N both east and west are more than 60 degrees away from it for about 58% of the winter daylight. The south sensor stays within 60 degrees of it all day.

The server blends the four readings into one colour per moment, which is what the grid shows. Each sensor's weight depends only on where the sun is and which way that sensor faces, so a sensor facing the sun counts for a lot and one facing away for almost nothing. The dome takes over at midday and at night. Under cloud, all four read nearly the same sky, so the blend barely moves. The mixing is done in CIE XYZ, not on colour temperature, which does not average properly: a 50/50 mix of 2000K and 6500K light is about 3225K when the light is mixed, but 4250K if you average the numbers. Brightness comes from the dome alone.

## From light to colour

On the server, correlated colour temperature (CCT) alone collapses a two-dimensional colour to a single number along the blackbody curve, discarding whether the light sits slightly green or slightly magenta of a true blackbody at that temperature. The server recovers that as **Duv**, computed from `x, y` using the CIE 1960 UCS transform and a closed-form fit to the Planckian locus (Ohno, 2011), accurate to a few parts in 10⁻⁴ across the daylight range. Each reading is also stamped with the sun's elevation and azimuth at that instant, so a colour can be read against time of day and season.

The server averages readings into ten-minute samples, which is what the project page's grid is built from: one cell per London day, each a gradient of the two hours at dawn.

The colour you see is the measured chromaticity rendered as true colour, not a Kelvin-to-RGB approximation. `x, y` is converted to CIE XYZ at unit luminance, then to linear sRGB with the standard D65 primary matrix. Out-of-gamut negative values are clipped, and the result is normalised so the brightest channel reads full strength. Brightness is deliberately discarded, so the display is a pure colour comparison rather than an exposure match. sRGB gamma is applied and the three channels are rounded to 8 bits, giving the `hex` value.

## Calibration

Each sensor is calibrated separately against a trusted physical reference, because a flat diffuser with a visor does not respond like the dome. The correction is a 3×3 matrix on the raw CIE `x, y`, applied when a reading arrives. A matrix is used rather than two separate adjustments in mireds and Duv, because these sensors' colour-temperature and tint errors interact, which two independent corrections cannot model. Raw values are never overwritten: the calibrated values sit alongside them, so a fit can be refined or redone as more reference data comes in.

The reference comes from a direct comparison indoors, before a unit goes outside. In November 2026 the unit was set under a rented colour-tunable studio light (an ARRI SkyPanel S30-C) and read against a Lit Duo 1 colour meter, with each sensor facing the light in turn, stepping through the daylight range of colour temperatures and through green and magenta tints. Each of the four sensors was fitted on 18 reference points, giving errors of 39 to 51K. On a point held out of the fit, all four read within 26K of the meter.

A check against the meter under real sun, which the studio light cannot stand in for, is currently in progress.

## Contact

**Paul Calver** — [paulcalver@me.com](mailto:paulcalver@me.com)

Get in touch about putting a sensor on a roof somewhere the network does not yet reach, or about the project generally.

## Licence

The text and images are released under the MIT licence, see [LICENSE](LICENSE).
