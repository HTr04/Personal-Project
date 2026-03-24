# stm32-motor-yaw-test-stand

Minimal firmware repository for the STM32-based motor yaw test stand.

## Structure
- `firmware/cube/` : STM32CubeMX / CubeIDE generated project
- `firmware/app/inc/` : handwritten headers
- `firmware/app/src/` : handwritten source
- `tools/` : optional helper scripts

## Rule
Keep generated code in `firmware/cube/`.
Keep project logic in `firmware/app/`.