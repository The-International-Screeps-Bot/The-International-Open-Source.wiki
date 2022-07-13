## Introduction

Stats exist to provide users with an understanding of how the bot is doing, they can be used in
grafana as well. See `grafanaModel.json` for a pre-built JSON structure to use in your grafana dashboard.

![image](https://user-images.githubusercontent.com/45623682/176963583-7b4a1a4e-0c91-47a1-ac01-9b6905829bfd.png)

There are a few levels of roomStats:
1. Off
2. Partial on
3. Complete
See the image with numbers behind them for what is logged when

## Room memory and CPU saving
There is a lot is done to keep this as low as possible, mostly optimizations on what
is called when and JSON key

Rooms use ~0.012 CPU and 150 bytes per room. 

### Room memory keys

```TS
     interface RoomStats {
          cl?: number // controllerLevel
          eih: number // energyInputHarvest
          eiet?: number // energyInputExternalTransferred
          eib?: number // energyInputBought
          eou?: number // energyOutputUpgrade
          eoro: number // energyOutputRepairOther
          eorwr?: number // energyOutputRepairWallOrRampart
          eob: number // energyOutputBuild
          eoso?: number // energyOutputSold
          eosp?: number // energyOutputSpawn
          mh?: number // mineralsHarvested
          es: number // energyStored
          cc: number // creepCount
          cu: number // cpuUsage
     }
```