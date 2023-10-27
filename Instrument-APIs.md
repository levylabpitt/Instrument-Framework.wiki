# Instrument Framework Abstract Methods

The parameters below are written in the following format: `Name (Units) [datatype]`

## Cryostat
### Angle/Rotate
Get Angle.vi:
- Return: `Angle (°) [dbl]` and `Status [str]`
- Params: `Axis [uint enum {Axis 1, Axis 2}]`

Set Angle.vi:
- Return: `Angle (°) [dbl]`
- Params: `Angle (°) [dbl], Rate (°/min) [dbl], Axis [uint enum {Z, X, Y}]`

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/c4d52b59-af85-4bb0-ab32-b45628fed3a5)

### Chamber
Get Chamber.vi:
- Return: `status [str]`

Set Chamber.vi
- Params: `action [str]`

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/7b0a852f-4429-48b4-a875-97b95eb0d4a0)

### Heater
Get Heater.vi
- Return: `Current (A) [dbl], Status [str]`
- Params `Channel [int]`

Set Heater.vi
- Params `Current (A) [dbl], Channel [int]`

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/d9fd171c-bdb5-4972-a601-17c78e0c9ec7)

### Magnet
Get Magnet.vi
- Return: `Field (T) [dbl], Status [Str], Finished? [bool]`
- Params: `Axis (uint enum {Z, X, Y})`

Set Magnet.vi
- Params: `Field (T) [dbl], Rate (T/min) [dbl], Axis [uint enum {Z, X, Y}], Mode [uint enum {Persistent, Driven}]`

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/07f3bbc7-e183-4c1d-bfb0-28c075641ea1)

Wait for Magnet Setpoint.vi
- Params: `Setpoint (T) [dbl], Tolerance (T) [dbl], Axis [uint enum {Z, X, Y}]`

### Cryogen Level
Get Nitrogen Level.vi
- Return: `LN2 Level (%) [dbl]`

Get Helium Level.vi
- Return: `LHe Level (%) [dbl]`

### Pressure
Get Pressure.vi
- Return: `Pressure (mbar) [dbl]`
- Params: `Channel (int)`

### Temperature
Get Temperature.vi
- Return: `Temperature (K) [dbl], Status [str], Finished [bool]`
- Params: `Channel [int]`

Set Temperature
- Params: `Temperature (K) [dbl], Rate (T/min) [dbl], Channel [int]`

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/e70096fe-bc2f-4bd2-9e59-6560ade14cf9)

Wait for Temperature Setpoint.vi
- Params: `Setpoint (K) [dbl], Tolerance (K) [dbl], Channel [int], Type [enum {In Range, Less, Greater}]`

## Capacitance Bridge
Get Capacitance.vi
- Return: `Capacitance (pF) [dbl]`
- Params: `Channel [int]`

## Delay Line
Get Delay.vi
- Return: `Delay (ps) [dbl], Finished? [bool]`

Set Delay.vi
- Params: `Delay (ps) [dbl], Rate (ps/s) [dbl]`

## Lockin

## Strain
Get Strain.vi
- Return: `Strain (V) [dbl]`
- Params: `Channel [int]`

Set Strain.vi
- Params: `Strain (V) [dbl], Slew (V/s) [dbl], Channel [int]`

## VNA
Get Data.vi

Set Average.vi

Set Format.vi

Set Measurement.vi

Set Power.vi

Set Sweep.vi

## VSource
Get Bias Voltage.vi
- Return: `Bias Voltage (V) [dbl]`

Set Bias Voltage.vi
- Params: `Bias Voltage (V) [dbl], Channel [int]`