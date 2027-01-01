# NativeMetal for marble

The [marble device repository](https://github.com/UniXNU/UniXNU-marble/tree/os27) pins this Adreno 725 driver at `drivers/NativeMetal`. Clone the device repository with `--recurse-submodules`, provision the [build inputs](https://github.com/UniXNU/UniXNU-marble/blob/os27/docs/build.md), and run `./marble build` from its root. The build compiles the host AIR compiler and device plugin together. The device commit records the matching kernel and driver revision.

The [Metal frontend](objc/NativeAdrenoMetalV2) encodes commands and manages resources. The [AIR compiler](cpp/air-to-nir) translates shaders through Mesa NIR and IR3. The [render planner](rust/metal-plan) orders passes, the [PM4 emitter](cpp/pm4-a740) produces GPU commands, and the [XNU backend](rust/backend-xnu-adreno) submits them to the board driver.

Changes follow the branch’s first-parent Git history. The project builds on [UniXNU NativeMetal](https://github.com/UniXNU/NativeMetal).
