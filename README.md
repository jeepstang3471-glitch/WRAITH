# W.R.A.I.T.H. | Ground Robotics

**SCRAPYARD LABS · Mobile prototype · Field testing**

W.R.A.I.T.H. transforms a reclaimed powered mobility chassis into a remotely operated research rover. The project explores how robust, affordable robotics can be developed using repurposed hardware rather than expensive purpose-built platforms.

## Engineering overview

| Subsystem | Design baseline |
|---|---|
| Chassis | Reclaimed Pride Quantum 600 mobility base |
| Drive | Dual ElectroCraft DC gearmotors |
| Motor control | Basicmicro MCP266 dual-channel controller |
| Operator input | DumboRC radio-control system |
| Power | Nominal 24 V battery system |
| Onboard computing | Onboard PC for local processing and development |
| Depth sensing | Onboard depth camera for spatial perception experiments |
| Vision | FPV camera integration and machine-vision experiments |

## System architecture

```mermaid
flowchart LR
 A[Operator] --> B[RC receiver] --> C[Dual motor controller] --> D[Left and right drive motors]
 E[Battery system] --> C
 F[FPV camera] --> G[Operator display]
 H[Depth camera] --> I[Onboard PC]
 I --> J[Perception and depth processing experiments]
```

## Onboard computing and depth perception

W.R.A.I.T.H. carries its own onboard PC and depth camera, providing a platform for local computing and spatial sensing. The camera supports experiments with depth measurement, environmental geometry and obstacle recognition. The onboard PC provides a foundation for machine-vision development, sensor processing and logging. These are development goals; autonomous driving is not claimed.

The manual RC drive remains the established control baseline, independent of the onboard perception experiments.

## Development record

- [x] Reclaimed chassis selected and drive platform assembled.
- [x] Manual RC motion demonstrated in initial floor and line-of-sight field tests.
- [x] Camera-based vision experiments performed separately.
- [x] Onboard PC and depth camera installed.
- [ ] Validate depth sensing and local processing performance.
- [ ] Complete FPV integration and measure practical performance.
- [ ] Evaluate runtime, thermal behavior, repeatable stopping and loss-of-link behavior under controlled conditions.
- [ ] Evaluate separate low-bandwidth health telemetry with SKYLINK.

Manual operation remains the baseline; autonomous navigation and satellite control are not claimed. Hardware may change as testing progresses. This is a public engineering overview, not assembly or safety certification instructions.

[SCRAPYARD LABS portfolio](https://github.com/jeepstang3471-glitch)
