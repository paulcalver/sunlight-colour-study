# Archive

Earlier generations of the sensor unit, newest first. The [project README](../README.md) always describes the latest.

## The Wi-Fi unit (2026, shelved November 2026)

The first generation: one sensor under a dome, sending over Wi-Fi. Three were built (`sensor-00`, `sensor-01` and `sensor-02`).

### Hardware

An Adafruit QT Py ESP32-S2, an OPT4048 colour sensor under a diffusing dome, a Voltaic P126 solar panel (6V, 2W), a 2000 mAh LiPo battery, a BQ24074 charge controller, and a custom 3D-printed enclosure. Each unit was designed and hand-built, running on solar power alone with no mains connection.

![A sensor unit mounted at the top of a pole, seen from below against bright sky — the enclosure with its dome facing up, solar panel angled beneath it, sun and cumulus cloud behind.](../media/deployed-prototype-still.jpg)

![Three views of a sensor unit: the assembled enclosure beside its solar panel, the same unit opened out to show the dome, the stacked boards and the battery sled, and the handheld reference colour meter reading 5417K at +0.005 Duv.](../media/prototype_01.jpg)

*Left: an assembled unit with its solar panel. Centre: the same unit opened out, with the dome and clamp ring, sensor deck, and the sled carrying the microcontroller, fuel gauge and charge controller. Right: the reference colour meter the units were calibrated against.*

### On the device

The microcontroller read the sensor, took its `x, y` chromaticity, and derived correlated colour temperature. `cct`, `lux`, `cie_x`, `cie_y`, the raw channel counts, a sensor-overload flag and battery state were packaged as JSON and published over MQTT to a self-hosted broker. Readings it could not send were kept on the device and published later, filed at the time they were taken, and it joined the strongest known Wi-Fi network in range. Captures were aligned to the wall clock, so units sampled at the same moments.

### Calibration

In September 2026 the three units were set under the same rented studio light and read against the same colour meter. One unit was to deploy to its site, another was to stay on the bench as a fixed reference, and every future unit was to be checked against that reference rather than against the meter each time.

Each unit was fitted with a 3×3 matrix on the raw `x, y`. Held-out tests on 21 reference points per unit predicted colour temperature to about 30 to 55K on the blackbody locus and Duv to about 0.001, against 135 to 260K and 0.003 to 0.005 for the earlier pair of separate adjustments.

### In the field

`sensor-01` went up on a London rooftop on 6 October 2026 and sent a day of colour each day until early November. Those days stay in the grid history.

The Wi-Fi units drew 65 to 70 mA through the day, measured on the roof, because the radio stayed connected. They could also only go where a usable network was in reach, and there are few such rooftops. Both pointed to the same next step: a unit that sleeps between readings and sends over the mobile network. The Wi-Fi units were shelved in November 2026 when the cellular unit took over.
