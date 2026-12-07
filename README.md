# VFE

<p align="center">
  <img src="docs/assets/vfe-lockup.png" alt="VFE — 德盟汽车科技" width="520">
</p>

**DM VFE Platform** is an in-house plug-in module and companion mobile app for BMW B58/S58 engines. It is designed and built by **德盟汽车科技** (DM Automotive), the automotive brand of **上海若邻汽车科技**.

This public repository is a product overview only. It does not contain source code, schematics, board files, protocol details, or other internal design material.

## What it is

VFE is a vehicle-side electronics platform: a host module in the car, a dedicated exhaust-valve submodule, and a Flutter app on the driver's phone. The host talks to the vehicle and to the app over Bluetooth Low Energy. The valve submodule drives the exhaust valve and can return control to the car.

The first product focus is BMW vehicles with B58 or S58 engines, starting with G- and U-series coverage. The module is intended for professional installation; it is not a customer self-install product.

The project is led by [Fenghua Wang](https://github.com/Fenghua-Wang) and developed by a small in-house team.

## Key features

The companion app already has a home screen and the modules below. Several of them are in active development or still in bench / vehicle testing, and that is called out where it matters.

- **Live engine data** — customizable gauges, peak hold, threshold alerts, and a shift light, fed by a live data stream from the host module (vehicle testing in progress).
- **Exhaust valve control** — open, 50%, close, and return-to-stock commands from the app (firmware and hardware currently in bench testing).
- **Performance timing** — acceleration, mid-range elasticity, braking, and a reaction-light challenge mode.
- **Power and torque display** — switchable between an ECU torque × rpm path and a physics estimate (not a dynamometer measurement), with unit and range controls.
- **Fuel views** — fuel-consumption displays in the app (in development).
- **G-meter** — longitudinal g derived from vehicle speed, with calibration support (lateral g is not in the first release).
- **Track and trip tools** — session recording, replay, CSV export, offline path, and custom tracks (the first release uses an offline grid, without online map tiles).
- **Gear recognition and learning** — gear detection from speed and rpm, with a guided learning flow.
- **Vehicle catalog** — model selection and vehicle parameters, with initial coverage focused on G- and U-series BMW vehicles that use B58 or S58 engines.
- **Trip video overlay** — record and export a drive video with a telemetry overlay (in development).
- **Over-the-air updates** — firmware packaging, a bootloader path, and in-app update support are in development, together with device activation and feature entitlement.

A diagnostics (DTC) entry exists on the home screen as a placeholder; reading and clearing fault codes is not implemented yet.

<p align="center">
  <img src="docs/assets/vfe-app-home.png" alt="VFE app home, design mock" width="320">
</p>

<p align="center"><sub>App home design mock from the official brand kit — not a release screenshot.</sub></p>

## Architecture

High-level only. Internal buses, pinouts, and protocol details are intentionally omitted.

```mermaid
flowchart LR
  App["VFE mobile app<br/>Flutter · Android and iOS"]
  Host["Host module<br/>STM32 F105"]
  Valve["Valve submodule<br/>STM32 F103"]
  Vehicle["Vehicle<br/>BMW B58 / S58 engines"]

  App <-- "Bluetooth Low Energy" --> Host
  Host --- Valve
  Host <-- "live data and valve path" --> Vehicle
  Valve --- Vehicle
```

The host is the vehicle-facing controller: live data, wireless connection to the phone, and coordination of the valve submodule. The valve submodule drives the exhaust valve with MOSFET PWM and can hand control back to the vehicle. Hardware is designed in-house; a host board revision is in small-batch trial production, and a further hardware revision is in design.

## Tech stack

| Area | What we use |
| --- | --- |
| Host firmware | Embedded C on STM32 F105, including bootloader and OTA-client work |
| Valve firmware | Embedded C on STM32 F103, MOSFET PWM valve drive |
| Mobile app | Flutter (Dart), targeting Android and iOS; Android internal test builds are already in use |
| Phone link | Bluetooth Low Energy |
| Hardware | In-house schematic and PCB design (KiCad) |
| Cloud services | Device activation, feature entitlement, and OTA services — in development |

## How we build it

VFE is designed in-house by a small team at 德盟汽车科技, with AI coding agents used throughout development and review. Application features are implemented through a clean-room engineering process: public requirements and our own specifications on one side, original code, icons, and industrial design on the other. Source repositories remain private.

## Status and roadmap

VFE is an active product program, not a general retail release yet.

**Now**

- In-house host and valve hardware; host boards in small-batch trial production
- Flutter app in active development, with Android internal test builds
- Live engine-data path in vehicle / bench testing
- Exhaust-valve control in bench testing
- OTA, activation, and entitlement in development

**Next**

- Finish bench and vehicle validation for valve control and live engine data
- Continue OTA and the update path into the app
- Broaden vehicle coverage beyond the first G- and U-series set
- Diagnostics (read / clear fault codes) after the product protocol for that work is ready

## Trademark notice

BMW is a trademark of BMW AG. VFE is an independent aftermarket product from 德盟汽车科技. It is not manufactured, authorized, or endorsed by BMW AG.

## Contact

- **德盟汽车科技** (DM Automotive) · **上海若邻汽车科技**
- GitHub organization: [dm-automotive-tech](https://github.com/dm-automotive-tech)
- Project lead: [Fenghua Wang](https://github.com/Fenghua-Wang)

No source, hardware files, or support intake are provided in this repository.

---

## 中文简介

VFE（DM VFE Platform）是德盟汽车科技（上海若邻汽车科技）自研的插装模块和手机配套 App，面向搭载 B58 / S58 发动机的宝马车辆。系统包括车内主机、排气阀门子模块，以及基于 Flutter 的 Android / iOS 应用：可看实时发动机数据，控制排气阀门，并提供加速测试、功率显示、油耗、G 值、赛道行程和视频叠加等功能。硬件为自研设计，主机板已进入小批量试产；阀门控制和发动机数据流正在台架 / 实车测试，OTA 升级仍在开发中。本仓库只做公开介绍，不含源代码、原理图或内部设计文件。产品需专业安装，目前尚未面向零售全面发售。
