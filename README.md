# NativeMetal for marble

The default `os27` branch targets the Adreno 725 in the Redmi Note 12 Turbo and POCO F5 (SM7475) running iOS 27.3.1 (24C101). Pair it with the [marble device repository on os27](https://github.com/FoXLinne/UniXNU_marble/tree/os27).

## Build for marble

Check out this repository at `work/upstream/NativeMetal` alongside `work/UniXNU-marble`. The device repository builds the Mesa libraries, links the arm64e Metal bundle and packages it with the matching kernel. See the [iOS 27 port notes](https://github.com/FoXLinne/UniXNU_marble/blob/os27/docs/IOS27-PORT.md) for local inputs, build commands and device results.

## Driver components

- The [Metal frontend](objc/NativeAdrenoMetalV2) handles resources, pipelines and command encoders.
- The [AIR compiler](cpp/air-to-nir) translates Apple AIR through Mesa NIR to Adreno IR3 and caches compiled shaders.
- The [render planner](rust/metal-plan) tracks resources, dependencies and render passes. The [PM4 emitter](cpp/pm4-a740) generates GPU commands for the selected chip.
- The [XNU backend](rust/backend-xnu-adreno) maps buffers and submits command batches. The display path supports UBWC 4.0 scanout when enabled by the board driver.

This branch builds on [UniXNU/NativeMetal](https://github.com/UniXNU/NativeMetal), which also supports Adreno 740 and 750 on macOS and iOS/iPadOS. See the [upstream documentation](https://unixnu.com/drivers/native-metal) and [component catalog](https://unixnu.com/reference/components).

## Archived release

The [os18 driver](https://github.com/FoXLinne/NativeMetal/tree/os18) and [matching device branch](https://github.com/FoXLinne/UniXNU_marble/tree/os18) are archived and deprecated. They preserve iOS 18.7.11 (22H384) for historical builds.
