# NativeMetal for marble

This repository supplies the Adreno 725 Metal driver for marble. The [device development guide](https://github.com/FoXLinne/UniXNU_marble/blob/os27/README.md) covers the workspace, required inputs, build, RootStage and installation. The device build compiles this checkout and packages the driver with its matching kernel.

The [Metal frontend](objc/NativeAdrenoMetalV2) encodes commands and manages resources. The [AIR compiler](cpp/air-to-nir) translates shaders through Mesa NIR and IR3. The [render planner](rust/metal-plan) orders passes, the [PM4 emitter](cpp/pm4-a740) produces GPU commands, and the [XNU backend](rust/backend-xnu-adreno) submits them to the board driver.

Changes follow the branch’s first-parent Git history. The project builds on [UniXNU NativeMetal](https://github.com/UniXNU/NativeMetal).
