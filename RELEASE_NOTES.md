# littlefs Microservice 1.0

## Analyse

### License Check

littlefs is BSD-3-Clause. Copyright lines name the littlefs authors (2022) and Arm Limited (2017). The notice forbids using the Arm name to endorse a product. Keep the notice with the sources.

### Required Resources

Storage. littlefs is the filesystem. It does not use the FileSystem resource.

### Design Decisions

`LFS_NO_MALLOC` is set. The caller supplies the cache buffers. Memory copies stay inside the microservice.

## Test Environment

- Simulator: `make CONFIG=sim simulator`. Pass is `usTest : SUCCESS`.
- A Storage pass is `usTest : SUCCESS` on Cortex-M33 and ESP32-C6.

| Core | Result |
|------|--------|
| Cortex-M0+ | no Storage resource on this factory, no fault |
| Cortex-M4 | no Storage resource on this factory, no fault |
| Cortex-M33 | pass |
| ESP32-C6 | pass |
