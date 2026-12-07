The Remote Control server listens for connections on a single port number. Examples of standard port numbers include SSH (22), HTTP (80), HTTPS (443), and [many others](https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers). Because there can be several Instrument Framework applications running simultaneously on a single computer, it is important for each application to have a unique port number. Below is a (hopefully comprehensive) list of port numbers used in the Levy Lab. When you develop a new application please choose a unique number and add it to the list below.

## Default
* 6341: Instrument/Remote Control default

## Temperature Control
* 10023: TemperHum

## Control Experiment
* 15213: Control Experiment
* 15260: Transport Server

## Leiden DRs
* 10024: Leiden TC (AVS47B)
* 10025: Leiden TC (Z Bridge)
* 10026: Leiden FP (GHS/MG/PT)

## Amplifiers
* 29159 (+ _i_ ): Krohn-Hite Model 7008 (where _i_ = (1, 2, ...) represents the _i_ th amplifier)

## Multichannel Lock-In
* 29170: Multichannel Lock-In
* 29169: Multichannel Lock-In Streaming

## Oxford Magnets
* 21212: OI1820
* 21213: OIVRM

## Quantum Design Cryostats
* 29171: PPMS1
* 29172: PPMS2
* 29173: PPMS3
* 29174: OptiCool
* 29175: PPMS-W-1
* 29270: Simulated PPMS

## THz1 Instruments
* 55446: Montana (Cryostation)
* 55447: Element 2 (Laser)
* 55448: ASEQ LR1-B (USB Spectrometer)
* 55449: b&h SPD System (TCSPC)
* 55450: Santec TSL 210

## Strain Cell
* 60625: RP100

## Capacitance Bridge
* 60626: AH2500A

## Rotation Stages
* 20001: Xeryon XRT-U
* 20002: Attocube 3DR

## Nanopositioner Stages
* 68102: Attocube 311 [OptiCool]