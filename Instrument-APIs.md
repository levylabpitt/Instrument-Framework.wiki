# Instrument Framework Abstract Methods
## Cryostat
### Get Angle.vi
#### Arguments
```Axis (unint enum {Axis 1, Axis 2})```

### Set Angle.vi
#### Arguments
![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/c4d52b59-af85-4bb0-ab32-b45628fed3a5)

```Angle (°) (dbl), Rate (°/min) (dbl), Axis (uint enum {Z, X, Y})```

### Get Chamber.vi

### Set Chamber.vi
#### Arguments
![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/7b0a852f-4429-48b4-a875-97b95eb0d4a0)

```Action (str)```

### Get Heater.vi
### Set Heater.vi
![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/d9fd171c-bdb5-4972-a601-17c78e0c9ec7)

```Channel (int), Current (A) (dbl)```
### Get Magnet.vi
#### Arguments
Axis (uint enum {Z, X, Y})```

### Set Magnet.vi
![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/07f3bbc7-e183-4c1d-bfb0-28c075641ea1)

#### Arguments
```Field (T) (dbl, Rate (T/min) (dbl), Axis (uint enum Z, X, Y), Mode (uint enum {Persistent, Driven})```

### Get Nitrogen Level.vi
**returns** LN2 (%)

### Get Helium Level.vi
**returns** LHe (%)

### Get Pressure.vi
**returns** ```Pressure (mbar)```

**arguments** ```Channel (int)```

### Get Temperature
**returns** ```Temperature (K) (dbl), Status (str), Finished (bool)```

**arguments** ```Channel (int)```

### Set Temperature
![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/e70096fe-bc2f-4bd2-9e59-6560ade14cf9)

**arguments** ```Temperature (K) (dbl)```, ```Rate (T/min) (dbl)```, ```Channel (int)```

### Wait for Magnet Setpoint.vi
### Wait for Temperature Setpoint.vi

## Capacitance Bridge
### Get Capacitance.vi

## Delay Line
### Get Delay.vi
### Set Delay.vi

## Lockin

## Strain
### Get Strain.vi
### Set Strain.vi

## VNA
### Get Data.vi
### Set Average.vi
### Set Format.vi
### Set Measurement.vi
### Set Power.vi
### Set Sweep.vi

## VSource
### Get Bias Voltage.vi
### Set Bias Voltage.vi