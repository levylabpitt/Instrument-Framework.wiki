Beginning in v1.14 HELP will be more expansive (Issue #105)

Previous `HELP` case in `Handle Command.vi` only returned a list of possible API methods:

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/6a792d9b-73c3-4b3e-97b9-e7a05ab59a5b)

There is now a `Handle Help.vi` that will accept an argument for which command you want help for (ie `HELP IDN`. `HELP HELP`, `HELP YOURCOMMAND`, etc);

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/bcba2c8d-2bcf-4d87-b9c7-2bc801c89c36)

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/a885534d-e081-47d2-b6b2-60b01dcbca24)

`Get SMO Help.vi` is an override method that will provide return the documentation to construct the <JSON> Help Object:

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/dd71d3a3-9c33-4082-bd91-3c79ea05cb9e)