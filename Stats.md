# TL:DR

Every room has an `pre tick` to setup stats and `roomCommuneFinalEndTick` to handle gathered stats.
Every tick an `pre tick` and `end tick` function will be called to handle international stats and room stats.
The stats mid run are updated via `globalStatsUpdater` which can add values to specified path.

# Setup

No setup is required, choose your level of stats the following way:
- Memory.roomStats = 0 (off)
- Memory.roomStats = 1 (basic)
- Memory.roomStats = 2 (detailed) 

# Stats

```TS
    interface ControllerLevel {
        level: number
        progress: number
        progressTotal: number
    }

interface RoomStats {
        /**
         * Game Time
         */
        gt: number
        /**
         * Remote Count
         */
        rc: number
        /**
         * Remote Energy Stored
         */
        res: number
        /**
         * Remote Energy Input Harvest
         */
        reih: number
        /**
         * Remote Energy Output Repair Other (non-barricade structures)
         */
        reoro: number
        /**
         * Remote Energy Output Build
         */
        reob: number
        /**
         * Remote Room CPU Usage
         */
        rrocu: number
        /**
         * Remote Room Visuals Manager CPU Usage
         */
        rrvmcu: number
        /**
         * Remote Construction Manager CPU Usage
         */
        rcmcu: number
        /**
         * Remote Role Manager CPU Usage
         */
        rrolmcu: number
        /**
         * Remote Role Manager Per Creep CPU Usage
         */
        rrolmpccu: number
        /**
         * Remote End Tick Creep Manager CPU Usage
         */
        retcmcu: number
        /**
         * Remote Power Role Manager CPU Usage
         */
        rprmcu: number
        /**
         * Remote Power Role Manager Per Creep CPU Usage
         */
        rprmpccu: number
    }

    interface RoomCommuneStats extends RoomStats {
        /**
         * Controller Level
         */
        cl: number
        /**
         * Energy Input Harvest
         */
        eih: number
        /**
         * Energy Input Bought
         */
        eib?: number
        /**
         * Energy Output Upgrade
         */
        eou: number
        /**
         * Energy Output Repair Other (non-barricade structures)
         */
        eoro: number
        /**
         * Energy Output Repair Wall or Rampart
         */
        eorwr: number
        /**
         * Energy Output Build
         */
        eob: number
        /**
         * Energy Output Sold
         */
        eos: number
        /**
         * Energy Output Spawn
         */
        eosp: number
        /**
         * Energy Output Power
         */
        eop: number
        /**
         * Minerals Harvested
         */
        mh: number
        /**
         * Energy Stored
         */
        es: number

        /**
         * Batteries Stored *10
         */
        bes: number
        /**
         * Creep Count
         */
        cc: number
        /**
         * Total Creep Count
         */
        tcc: number
        /**
         * Power Creep Count
         */
        pcc: number
        /**
         * Spawn Usage as a decimal
         */
        su: number
        /**
         * Ally Creep Request Manager CPU Usage
         */
        acrmcu: number
        /**
         * Claim Request Manager CPU Usage
         */
        clrmcu: number
        /**
         * Tower Manager CPU Usage
         */
        tmcu: number
        /**
         * Spawn Manager CPU Usage
         */
        smcu: number
        /**
         * Combat Request Manager CPU Usage
         */
        cormcu: number
        /**
         * Defence Manager CPU Usage
         */
        dmcu: number
        /**
         * Spawn Request Manager CPU Usage
         */
        srmcu: number
        /**
         * Room CPU Usage
         */
        rocu: number
        /**
         * Room Visuals Manager CPU Usage
         */
        rvmcu: number
        /**
         * Construction Manager CPU Usage
         */
        cmcu: number
        /**
         * Role Manager CPU Usage
         */
        rolmcu: number
        /**
         * Role Manager Per Creep CPU Usage
         */
        rolmpccu: number
        /**
         * End Tick Creep Manager CPU Usage
         */
        etcmcu: number
        /**
         * Power Role Manager CPU Usage
         */
        prmcu: number
        /**
         * Role Manager Per Creep CPU Usage
         */
        prmpccu: number
    }

    interface CpuUsers {
        /**
         * International Manager CPU Usage
         */
        imcu: number

        /**
         * Creep Organizer CPU Usage
         */
        cocu: number

        /**
         * Map Visuals Manager CPU Usage
         */
        mvmcu: number

        /**
         * Power Creep Organizer CPU Usage
         */
        pccu: number

        /**
         * Tick Config CPU Usage
         */
        tccu: number

        /**
         * Room Manager CPU Usage
         */
        roomcu: number

        /**
         * Stats Manager CPU Usage
         */
        smcu: number
    }

    type InternationalStatNames = keyof CpuUsers
    type RoomStatNames = keyof RoomStats
    type RoomCommuneStatNames = keyof RoomCommuneStats

    interface Stats {
        lastReset: number

        lastTickTimestamp: number
        tickLength: number

        communeCount: number

        resources: {
            pixels: number
            cpuUnlocks: number
            accessKeys: number
            credits: number
        }

        cpu: {
            bucket: number
            usage: number
            limit: number
        }

        memory: {
            usage: number
            limit: number
        }

        heapUsage: number
        gcl: ControllerLevel

        gpl: ControllerLevel
        rooms: { [roomName: string]: Partial<RoomCommuneStats> }
        constructionSiteCount: number
        CPUUsers: CpuUsers
    }
```

# Customize

To add your own stats follow the process:

1. Add stats to targetted type like roomStats, cpuUsers or your own
2. If stat is International
    1. Add it at the right location in `internationalEndTick`, and `preTick` if required.
    2. Use average function if you want
3. If stat is RoomStat
    1. Add it at the right location in `roomCommuneFinalEndTick`, and pre tick if required
    2. Add it in `roomConfig`
    3 Add it in `GetLevelOfStatName`
    4. Only if remote stat, add the right communeName and remoteName in `GetRemoteStatsName`
    5. Use average function if you want

This should be it, come to our discord for more support.
