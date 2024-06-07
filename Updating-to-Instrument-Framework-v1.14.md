Instrument Framework v1.14 has many changes that will break your existing projects. This guide is meant to ease the pain while converting your code.

## Renamed Methods
- `Remote Client.vim` &rarr; `RemoteClient.vi`
- `Local Client.vim` &rarr; `LocalClient.vi`
- `Instrument.MessageToProcess.vi` &rarr; `Instrument.sendMessageToProcess.vi`
- `Instrument.LogPGSQL.vi` &rarr; `Instrument.logToDatabase.vi`
- `Variant to LV Data.vim` &rarr; `Variant to LV Data.vi` (deprecated in favor of `JSON-RPC.lvlib:JSON to LVtype.vim`)

## Deleted Methods
- `Get Client Type.vi`, `Write Client Type.vi`, and `Client Type` private data: these were used to choose Remote and Local connections...now leave up to the application code to distinguish
- `GET ALL.vim`
- `SET CONFIG.vim`

## Deleted Classes
- ~~`Instrument.VSource.lvclass`~~

## Changed Methods
#### `Get SMO RC Type.vi`

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/c0665fb3-addf-4400-b80d-46496e0a25a3)

&darr;&darr;&darr;&darr;&darr;&darr;&darr;&darr;

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/3a635113-5a4b-4253-8874-2d4f2135c426)

#### Updating `XX.Remote Client.vim`

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/b7684f26-75b5-4aaa-8cf1-0658d1dd0da8)

&darr;&darr;&darr;&darr;&darr;&darr;&darr;&darr;

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/f4576e34-dc70-4bf0-9d2d-0cede86a9fce)

#### Update `Handle setConfiguration.vi`

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/77a4cba5-818a-4e0d-90b9-5bc6f5583a49)

&darr;&darr;&darr;&darr;&darr;&darr;&darr;&darr;

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/500fabef-2e85-48f4-82a5-6fa9d52fde7e)

#### Update `Get SMO Name.vi`
- Add field for "Vendor"

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/b6304d94-32a5-4302-9039-2bac99b93a31)

&darr;&darr;&darr;&darr;&darr;&darr;&darr;&darr;

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/0b91198f-33b8-41ce-90a5-be8c5125ab86)

## v1.13 hardware abstraction and v1.14 database logging

Beginning in v1.13 communication with hardware was encouraged to be in `Instrument.XX.lvclass:process.vi`. In v1.14 it is **required** (`Open/Close Hardware.vi` will no longer be called by `Instrument.lvclass:process.vi`)

Similarly, `Instrument.lvclass:process.vi` handled logging by periodically polling the instrument for its state. Going forward `Instrument.XX.lvclass:process.vi` should handle instrument polling and forwarding the hardware status to the parent (which will then forward the message to the Logger process.)
