FC configuration commands and settings
=============

Debug and configuration is performed through AP named `copter` created by this UAV. Listed commands should be sent using UDP/IP to address `192.168.3.1`. It can be done with terminal and GUI tools in this project.

## Commands

 * `r` -- turn off motors

 * `flash (write|read) {N}` -- write/read settings into/from MCU's internal flash slot '{N}'.

 * `system esp (flash|run)` -- set onboard Wi-Fi chip to programming/run mode.
 
 * `info (imu | mag | baro | | dev | values | pid | gnss | ctrl | filter | irc)` -- get various values and infomation:
    * `imu` -- IMU data.
    * `mag` -- magnetometer data.
    * `baro` -- barometer data.
    * `dev` -- all devices status.
    * `values` -- configuration values.
    * `pid` -- PID values.
    * `gnss` -- GNSS data.
    * `ctrl` -- eLRS remote configuration values.
    * `filter` -- complimentary and LPF filters configuration values.
    * `irc` -- IRC device data.

 * `log set {l}` -- set log length to `{l}` records and if `{l}` greater than `0` start logging. If `{l}` is `0`, stop logging.
 * `log rget {b} {e}` -- get log records whose number starts from `{b}` and end with `{e} - 1`.
 * `log bget {n1}...{nN}` -- get batch of log records with numbers `{n1}...{nN}`.

 * `motor (lt|lb|rb|rt) (r|d)` -- set left-top/left-bottom/right-bottom/right-top motor direction to reverse/direct.
 * `motor (lt|lb|rb|rt) s` -- save left-top/left-bottom/right-bottom/right-top motor direction.

 * `apply [irc|dsp|log] -- apply IRC/DSP/log related settings set by `set` commands. If argument passed, all settings applied.

## Settings

Setting are values that can be set and got by `set` and `get` commands. Command below should come after `set` word to set corresponding value or after `get` word to get this value. 

 * `feature (matrixatt/notchen) {val}` -- addtional features:
    * `matrixatt` -- if {val} is non-zero use rotation matrices multiplication, otherwise calculate attitude using trivial rotation speed integration.
    * `notchen` -- if {val} is non-zero, motors noise notch filter is enabled, otherwise it is disabled.
 * `pid (tilt|yaw) mode (single/double)` -- switch to single/double PID loop mode for tilt/yaw.
 * `pid (tilt|stilt|yaw|syaw|throttle/climbrate/altitude/speed/pos) (p|i|d) {val}` -- set PID controller values:
    * `tilt` -- attitude PID controler P/I/D value.
    * `stilt` -- pitch/roll rotation speed PID controller P/I/D value.
    * `yaw` -- yaw PID controller P/I/D value.
    * `syaw` -- yaw rotation speed PID controller P/I/D value.
    * `throttle` -- acceleration PID controller P/I/D value.
    * `climbrate` -- climb speed PID controller P/I/D value.
    * `altitude` -- altitude PID controller P/I/D value.
    * `speed` -- speed over ground PID controller P/I/D value.
    * `pos` -- latitude/longitude position PID controller P/I/D value.
 * `pid feature (iscaling/attimax/thrimax/altclamp/yawclamp)` -- set PID controllers features:
    * `iscaling` -- I-term scaling value when in double PID loop mode for attitude.
    * `attimax` -- I-term maximum accumulated value for attitude PID controller.
    * `thrimax` -- I-term maximum accumulated value for vertical acceleration PID controller.
    * `yawclamp` -- yaw PID controller target clamping value.
 * `compl (attitude/yaw/climbrate/altitude/speed/pos) {val}` -- set complimentary filters time constants:
    * `attitude` -- filter that mixing accelerometer and gyroscope data to get pitch/roll value.
    * `yaw` -- filter that mixing gyroscope and magnetometer data to get yaw value.
    * `climb rate` -- filter that mixing acceleromter interated data and barometer data to get climb speed value.
    * `altitude` -- filter that mixing climb rate value and barometer data to get altitude value.
    * `speed` -- filter that mixing GNSS device and accelerometer data to get speed over ground value.
    * `pos` -- filter that mixing speed over ground value and GNSS device data to get latitude/longitude position.
 * `lpf (gyro/accel/mag/d/vaccel {val}` -- set low-pass filter's time constant for gyroscope/accelerometer/magnetometer/D-term/vertical acceleration.
 * `adj (rollthrust/pitchthrust) {val}` -- adjust motors thrust.
 * `adj thrust {val}` -- set motors thrust linearization factor
 * `adj (roll|pitch|yaw) {val}` -- set offset for roll/pitch/yaw (only for dual PID loop mode).
 * `adj acc (x|y|z) {val}` -- set x/y/z/ offset for accelerometer
 * `adj acc (xtscale/ytscale/ztscale) {val}` -- set x/y/z/ thermal relative scaling for accelerometer
 * `adj gyro (x|y|z) {val}` -- set x/y/z offset for gyroscope
 * `adj mag (x0|y0|z0) {val}` -- set x/y/z offset for magnetometer 
 * `adj mag (xscale|yscale|zscale) {val}` -- set x/y/z scale for magnetometer 
 * `adj mag (xthscale|ythscale|zthscale) {val}` -- set x/y/z thrust relative scaling for magnetometer 
 * `adj mag decl {val}` -- set magnetic declination for magnetometer 
 * `adj curr (offset|scale) {val}` -- set current meter offset/scale value.
 * `adj bat scale {val}` -- set battery voltage meter scale.
 * `adj althold (hover/tiltcoefmax/coefa/coefb/coefc) {val}` -- set altitude hold compensation values:
     * `hover` -- hover throttle value.
     * `tiltcoefmax` -- hover throttle maximum tilt compensation coefficient.
     * `coefa` -- propwash altitude compensation coefficient `a`.
     * `coefb` -- propwash altitude compensation coefficient `b`.
     * `coefc` -- speed over ground altitude compensation coefficient.
 * `ctrl (roll|pitch) {val}` -- set maximum roll/pitch tilt value in radians.
 * `ctrl (sroll|spitch) {val}` -- set roll/pitch rotation speed in for single loop mode in radians.
 * `ctrl (syaw|yaw) {val}` -- set yaw rotation speed for single/double loop mode in radians.
 * `ctrl sspeed {val}` -- set maximum speed for speed over ground control mode in m/s.
 * `ctrl spos {val}` -- set position change rate for latitude/longitude position control mode in m/s.
 * `ctrl accel {val}` -- set maximum acceleration for throttle loop.
 * `ctrl climbrate {val}` -- set maximum climb rate in m/s.
 * `ctrl altmax {val}` -- set maximum altitude in meters.
 * `irc (power|frequency)` -- set IRC VTX device power/frequency.
 * `motor (lt|lb|rb|rt) (val)` -- set left-top/left-bottom/right-bottom/right-top motor output channel index.
 * `log freq {val}` -- set log frequency.
 * `log recsize {val}` -- set log record size.
 * `log record {N} {name}` -- set '{N}'-th log field to value named '{name}'.


Log format
==========

Log records got by commands `log rget` and `log bget` are just lines
with set of space separated numeric strings and have such format:

```
    {CRC} {number} {v0} ... {vN}

```
, where `{CRC}` is CRC-8 sum of record line, `{number}` -- record
number and `{v0} ... {vN}` -- N record values.