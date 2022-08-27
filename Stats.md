## Introduction

Stats exist to provide users with an understanding of how the bot is doing, they can be used in
grafana as well.

```TS
    interface RoomStats {
        rc: number // remoteCount
        rcu: number // remoteCPUUsage
        res: number // remoteEnergyStored
        reih: number // remoteEnergyInputHarvest
        reoro: number // remoteEnergyOutputRepairOther
        reob: number // remoteEnergyOutputBuild
    }

    interface RoomCommuneStats extends RoomStats {
        cl: number // controllerLevel
        eih: number // energyInputHarvest
        eib?: number // energyInputBought
        eou: number // energyOutputUpgrade
        eoro: number // energyOutputRepairOther
        eorwr: number // energyOutputRepairWallOrRampart
        eob: number // energyOutputBuild
        eos: number // energyOutputSold
        eosp: number // energyOutputSpawn
        mh: number // mineralsHarvested
        es: number // energyStored
        cc: number // creepCount
        tcc: number // totalCreepCount
        cu: number // cpuUsage
        su: number // spawnUsage
    }
```