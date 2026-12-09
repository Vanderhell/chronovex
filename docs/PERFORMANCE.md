# Performance

## ESP32-S3 observation (2026-12-08)

Measured on ESP32-S3 revision v0.2 at 240 MHz with ESP-IDF 5.5.1, Xtensa GCC 14.2.0 and `-O3`. The harness used 31 paired samples of 1,000 calls and subtracted a matched no-op batch measured at 15 cycles/call.

| Function | Adjusted median cycles/call |
|---|---:|
| `chronovex_anim_duration_scale_u32` | 206 |
| `chronovex_motion_duration_u32` | below timer resolution (reported 0 after subtraction/clamping) |
| `chronovex_time_deadline_from_now_u64` | 14 |
| `chronovex_time_until_deadline_i64` | 13 |

These are measurements of representative harness inputs, not worst-case bounds. Main-task stack was configured to 3,584 bytes with 1,964 free bytes at the observed watermark; this is a single-run observation, not a stack bound. The ESP-IDF validation map attributes 270 bytes of linked flash sections and 0 bytes of static RAM sections to the 4 linked Chronovex production source objects. This is the source-object contribution in that validation image; it excludes runtime and test harness and is not a universal archive size.
