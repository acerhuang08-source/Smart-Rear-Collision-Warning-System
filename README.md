# Smart Rear Collision Warning System

A Raspberry Pi 5 based smart rear collision warning system using LiDAR and IMU sensor fusion.

## ioRadar701 離線解析與手動實機入口

歷史 raw.bin 可在不開 UART 的情況下解析：

```bash
PYTHONDONTWRITEBYTECODE=1 .venv/bin/python -m rear_warning.cli.ioradar701 \
  offline captures/ioradar701/capture-20261012T132538.259621+0800/raw.bin
```

ioRadar701 的 230400/8N1 live 工具在列出設定後等待 Enter，單一程序負責接收、
解析、約 5 Hz 顯示及 raw／decoded／events／metadata／summary 保存。實體命令、
接線安全邊界、場景操作與目前未執行項目見
[2026-10-27 測試結果與操作表](docs/ioRadar701_解析與實機測試結果_2026-10-27.md)。
它尚未接入 BNO055、融合分類或 LED，也不可與其他 `/dev/ttyAMA0` reader 同時執行。

## ioRadar701＋BNO055 SHADOW

新入口以同一個純軟體核心執行完整週期、target selector、BNO055 因果配對、既有
距離趨勢／自身動作／相對分類及獨立距離警示候選。它固定為
`SHADOW／不控制實體警示`，不建立 GPIO 或 LED adapter。

真實保存檔重播（不開硬體）：

```bash
PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src .venv/bin/python \
  -m rear_warning.cli.ioradar701_shadow replay \
  captures/ioradar701/capture-20261027T015513.515409+0800
```

操作員確認接線與裝置 owner 後的手動 live 入口：

```bash
PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src .venv/bin/python \
  -m rear_warning.cli.ioradar701_shadow live \
  --port /dev/ttyAMA0 --baudrate 230400 \
  --i2c-bus 1 --bno055-address 0x29 \
  --duration 120 --confirm-hardware --plain
```

`--confirm-hardware` 與互動 Enter 之前是零硬體 I/O；裝置忙碌會退出，不會停止
服務或 kill owner。執行中可在同一終端輸入下列標記；每行按 Enter 後，以讀到完整
輸入行後的 host-monotonic 時間寫入 `events.jsonl`，replay 會保留 operator events：

```text
:event baseline_fixed_start
:event person_move_start
:event person_move_stop
```

此 SHADOW 入口目前直接執行一般 NDOF 初始化，**不載入 BNO055 calibration profile**；
新 capture metadata 會明記 `bno055_calibration_profile.loaded=false`。資料通過既有
quaternion／gravity 品質 gate 不等於四項 calibration 都到 level 3，也不等於磁碟
profile 與目前模組、firmware／axis map 相容。完整 schema、重播限制、啟停與驗證結果見
[Shadow 實作與驗證](docs/ioRadar701_BNO055_Shadow_實作與驗證_2026-10-27.md)。

## 手動開始：終端機 LIVE 偵測

在樹莓派本機、SSH 或 VS Code 互動終端機執行：

```bash
cd /home/topics/Projects/Smart-Rear-Collision-Warning-System && PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src .venv/bin/python -m rear_warning.cli.live_detection --port /dev/ttyAMA0 --baudrate 115200 --i2c-bus 1 --bno055-address 0x29 --confirm-hardware
```

列出設定後，**按 Enter 才開啟 UART／I²C**。真實量測經既有 coordinator、
synchronizer 與 fusion adapter，以約 5 Hz 原位更新中文面板，顯示距離、接近率、
動作證據、最近確認分類、待確認候選、原因、基準及健康狀態。
加 `--plain` 可使用原有逐行純文字；`TERM=dumb` 自動使用純文字。
視窗過小會提示並切換純文字。Ctrl+C 會恢復游標與一般終端畫面，關閉 UART、
讓 BNO055 回 CONFIGMODE、關閉 bus 並列出摘要。可加 `--duration 30` 限時，
或 `--refresh-hz 2` 調整顯示頻率。
不控制 LED，不自動停止占用感測器的程序。上述參數取自現行設定與既有實測
文件；此次僅調整終端機版面，沒有操作或重新驗證硬體。

詳見[繁體中文操作手冊](docs/終端機即時偵測.md)。前次離線展示成果保留如下。

## Offline competition demonstration

The repository includes a deterministic, hardware-free Traditional Chinese
player for four relative-motion scenarios. It runs synthetic sensor models
through the real synchronizer and `RelativeMotionFusionAdapter`, then embeds the
precomputed public outputs in one offline HTML file. It never controls GPIO or
physical LEDs. Generation and filming instructions are in
[the competition demonstration guide](docs/競賽錄影展示與模擬測試.md).

```bash
PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src .venv/bin/python \
  -m rear_warning.demo.cli \
  --output demo/rear-warning-demo.html \
  --trace-output demo/rear-warning-demo-data.json \
  --force
```

## Minimal warning chain

The current headless core connects the TFMini Plus Light Detection and Ranging
(LiDAR／光達距離感測器) to a Measurement Model（量測資料模型）, Warning Policy
（警示策略，將距離分類）, and replaceable Light-Emitting Diode Driver
(LED Driver／發光二極體驅動層):

```text
TFMiniPlusSerialDevice -> TFMiniPlusParser -> TFMiniPlusMeasurement
                                               |
                                               v
                   WarningPolicy -> WarningStateStabilizer
                                      |
                                      v
                              WarningController -> LedDriver
```

The default policy uses these boundaries:

| Distance | State | LED pattern |
| --- | --- | --- |
| `0 < distance < 1.5 m` | `DANGER` | red |
| `1.5 m <= distance <= 3.0 m` | `WARNING` | yellow |
| `3.0 m < distance <= 12.0 m` | `SAFE` | green |
| missing, non-numeric, non-finite, `<= 0`, or `> 12.0 m` | `SENSOR_FAULT` | red + yellow |

The thresholds live in `DistanceThresholds` and may be overridden in tests or
deployment configuration. Invalid data is never treated as safe.

Hysteresis is enabled after the stateless policy classification. Dangerous
states still enter at the original thresholds. `DANGER` remains below 1.7 m,
releases to `WARNING` from 1.7 m through 3.2 m, and may release directly to
`SAFE` only above 3.2 m. `WARNING` likewise releases to `SAFE` only above 3.2 m
(exactly 3.2 m remains `WARNING`). These release thresholds live in the
configurable `HysteresisThresholds`; the current 0.2 m margins are initial
values that still need physical tuning. No moving average, median filter, or
other distance filtering is applied.

> Hysteresis status: physical validation pending; pre-hysteresis baselines only.
> Distance filtering: disabled. Release margin: initial/tunable 0.2 m.

`WarningPolicy` performs no input/output (I/O／輸入輸出). `ThreeColorLedDriver`
only maps states to an injected `DigitalOutput`; it does not import a GPIO
library. The physical `GpioZeroDigitalOutput` adapter uses
`gpiozero.OutputDevice` with an explicit `LGPIOFactory(chip=0)` backend.

The documented active-high BCM assignment is centralized in
`LedPins.raspberry_pi_default()`:

| LED | BCM GPIO | Physical pin | Initial value |
| --- | ---: | ---: | --- |
| Red | 17 | 11 | off |
| Yellow | 27 | 13 | off |
| Green | 22 | 15 | off |

Each GPIO connects through its own current-limiting resistor to the LED anode;
each cathode connects to GND.

## Tests and diagnostics

Install the development dependencies and run all hardware-free tests:

```bash
python -m pip install -e ".[dev]"
pytest
```

This software-only installation does not require gpiozero or lgpio. On the
Raspberry Pi that will run the physical diagnostics, install the optional
hardware dependencies as well:

```bash
python -m pip install -e ".[dev,hardware]"
```

The tests use fake serial, gpiozero-device, pin-factory, and digital-output
implementations, including a full valid UART frame to LED-state test. `pytest`
never opens a real GPIO chip, so no Raspberry Pi or LED is required.

The existing TFMini Plus UART diagnostic opens a real serial device and must be
run only after confirming the device path is not owned by another process:

```bash
tfmini-plus-diagnostic --port /dev/serial0 --duration 10
```

The physical LED diagnostic shows red, yellow, green, then `SENSOR_FAULT`
(red + yellow), with all outputs off initially and after completion. It refuses
to create the GPIO adapter unless the explicit confirmation flag is present:

```bash
led-diagnostic --confirm-hardware
led-diagnostic --confirm-hardware --step-seconds 2
```

Before running it, verify the wiring above and ensure no other process owns
GPIO17, GPIO27, or GPIO22. This command performs real GPIO switching; do not run
it as part of automated tests. `Ctrl+C`, errors, normal completion, and process
exit all trigger best-effort LED shutdown and resource release.

## Physical warning-chain diagnostic

`rear-warning-diagnostic` runs the bounded, headless end-to-end chain:

```text
/dev/ttyAMA0 -> TFMiniPlusSerialDevice -> TFMiniPlusParser
-> TFMiniPlusMeasurement -> WarningPolicy -> WarningStateStabilizer
-> WarningController
-> ThreeColorLedDriver -> GpioZeroDigitalOutput -> physical LEDs
```

It accepts `--port`, `--baudrate`, `--timeout`, `--duration`,
`--max-samples`, `--red-pin`, `--yellow-pin`, `--green-pin`,
`--gpio-chip`, and `--confirm-hardware`. At least one of `--duration` or
`--max-samples` is required, so the command cannot run unbounded by default.
`--max-samples` counts parsed frames only: if no frame ever arrives (for
example, a disconnected sensor), a run limited only by `--max-samples` keeps
reading until `Ctrl+C`, so include `--duration` for a hard time bound.
`--timeout` must be positive: a non-blocking `0` read makes most reads empty,
so the LEDs would alternate between the measured state and `SENSOR_FAULT`.

Without `--confirm-hardware`, the command prints the selected UART, GPIO,
threshold, and LED mapping, then exits without constructing either hardware
adapter. With confirmation, gpiozero is given an explicit lgpio factory; setting
`GPIOZERO_PIN_FACTORY=lgpio` is also recommended for consistency with other
gpiozero utilities.

The gpiozero/lgpio modules are loaded lazily only after hardware confirmation.
If the `hardware` extra is absent, the command exits with an installation hint
instead of a `ModuleNotFoundError` traceback. Any UART or GPIO cleanup failure
makes the diagnostic fail; only `cleanup_completed=true` represents a fully
successful integrated run.

The existing `tfmini.service` may already own `/dev/ttyAMA0`. After checking the
wiring and confirming that interrupting that service is safe, the operator can
manually run the following commands. These are examples only and are never run
by the automated test suite:

```bash
sudo systemctl stop tfmini.service

GPIOZERO_PIN_FACTORY=lgpio rear-warning-diagnostic \
  --port /dev/ttyAMA0 \
  --baudrate 115200 \
  --timeout 0.1 \
  --duration 10 \
  --confirm-hardware

sudo systemctl start tfmini.service
```

The diagnostic reports state changes instead of every sensor frame and prints a
final statistics/cleanup summary. Empty reads and rejected/incomplete frames are
fail-safe `SENSOR_FAULT`, not `SAFE`. Parser and serial exceptions are reported,
then the command attempts to close UART, turn off all LEDs, close all output
devices, and release the lgpio factory. `Ctrl+C` performs the same cleanup.
`cleanup_completed=true` is emitted only if both UART and GPIO cleanup succeed.

At startup its logical state is `SENSOR_FAULT`, because no valid distance has
yet been observed, while all three physical LEDs remain off. The first valid
measurement produces the first policy-driven LED pattern and a transition such
as `SENSOR_FAULT -> SAFE`. A timeout before that measurement displays the
red-plus-yellow `SENSOR_FAULT` pattern without falsely reporting a safe state.

The existing 10-second and 30-minute physical validation results are
pre-hysteresis historical baselines. They verify the UART-to-LED chain, but do
not yet validate the current hysteresis behavior on physical hardware. The
30-minute run on 2026-08-24 recorded 176,609 valid measurements, no empty reads,
parser errors, or sensor faults, and successful cleanup. Boundary-state
oscillation was observed and is documented with the complete summary and
follow-up work in
[the warning-chain architecture document](docs/警示鏈架構.md#2026-08-24-30-分鐘實體整合驗證).

## BNO055 software device and diagnostic

The BNO055 support is an independent, headless sensor stack. Pure register
conversion functions create frozen measurement models; `BNO055Device` uses an
injected register-I/O interface; and the optional `smbus2` adapter is loaded
only after explicit hardware confirmation. It is not connected to
`WarningPolicy`, the warning controller, TFMini Plus, or the LEDs.

The confirmed module is a 3.3 V GY-BNO055 on I2C bus 1 at address `0x29`.
Read-only identification returned `A0/FB/32/0F` for the BNO055,
accelerometer, magnetometer, and gyroscope IDs in all 20 attempts, with
`ST_RESULT=0x0f`. Its power-on state was CONFIGMODE, and `SYS_ERR=0x09` was
observed before entering fusion mode. Two physical NDOF runs are recorded below.
All raw local logs are excluded from Git.

`bno055-diagnostic` requires `--duration` or `--max-samples`. Its optional
`--data-ready-timeout` defaults to 2 seconds. Without
`--confirm-hardware` it prints the bus, address, requested NDOF mode, and
planned register writes, returns code 2, and neither imports `smbus2` nor opens
an I2C bus. A future explicitly authorized physical run may use:

```bash
bno055-diagnostic --bus 1 --address 0x29 --duration 10 --confirm-hardware
```

This command writes CONFIGMODE, page 0, normal power, default SI/degree units,
and NDOF mode. After the minimum mode-switch delay it polls for at most two
seconds, every 20 ms, and proceeds only when mode is `0x0c`, system status is
`0x05`, and system error is `0x00`. Every measurement rechecks status and error.
Euler, quaternion, linear-acceleration, and gravity fields come from one
continuous 26-byte read; temperature, calibration, and system state are read
separately afterward. An I/O-free quality check also requires finite decoded
values, a quaternion norm from 0.5 through 1.5, and a gravity norm from 5 through
15 m/s². These broad limits reject incomplete startup frames; they do not require
non-zero Euler angles or linear acceleration, and they are not a calibration
threshold.

After NDOF readiness, a second bounded phase polls for the first quality-valid
measurement. The monotonic deadline and `ceil(timeout / 0.02) + 1` attempt cap
make this finite even with a stalled or backward injected clock. Startup frames
that have valid fusion state but incomplete quaternion/gravity are counted as
discarded and are not printed as measurements. Sampling duration begins with
the first quality-valid frame, which is sample 1. A later state or data-quality
failure is not discarded: it terminates the diagnostic with a non-zero result.
`Ctrl+C` reports interruption and returns 130; zero samples, I2C errors, and
cleanup failures also return non-zero. Cleanup returns to CONFIGMODE when
configuration began and always attempts to close the bus.

### 2026-08-28 first 10-second NDOF run

The authorized run used bus 1/address `0x29`, a 0.1-second interval, and a
10-second duration. Identity was `0xa0/0xfb/0x32/0x0f`; readiness reached
mode/status/error `0x0c/0x05/0x00`. The original CLI counted 94 samples over
10.028 seconds of sampling and 10.115 seconds total (`9.374 Hz`), with zero I2C
read errors, zero runtime-state errors, successful cleanup, exit code 0, and a
post-cleanup mode of `0x00`. `tfmini.service` remained active. Final calibration
was `(0,3,0,0)`; calibration 3 was not a success requirement.

The original first frame had all-zero quaternion and gravity. Frame 2 at
monotonic timestamp `6824.142549` was the first reasonable frame, and all
remaining frames were reasonable under the broad limits above, so 93 of the
original 94 frames were data-quality valid. The final frame had quaternion
`(0.999146,-0.003235,-0.041626,-0.000183)` and gravity
`(0.810,-0.060,9.770)`. Thus the run demonstrated working I2C communication,
NDOF entry, stable runtime fusion state, and CONFIGMODE cleanup, while revealing
the startup-frame validation gap. It was not a complete data-quality pass.

### 2026-08-28 quality-gate regression

The second authorized 10-second run used the corrected quality gate with a
2.0-second data-ready timeout and a maximum of 101 attempts. Readiness again
reached `0x0c/0x05/0x00`. Three startup frames had zero quaternion and gravity
norms and were discarded; the first valid frame arrived after 0.090 seconds.
The formal sample set contained 94 measurements over 10.019 seconds of sampling
and 10.194 seconds total (`9.382 Hz`). There were zero I2C read, runtime-state,
and runtime-data errors; the run was not interrupted, cleanup succeeded, exit
code was 0, post-cleanup mode was `0x00`, and `tfmini.service` remained active.

Every formal measurement was finite, had quaternion norm in `0.5–1.5`, gravity
norm in `5–15 m/s²`, and state `0x0c/0x05/0x00`. First and last quaternion norms
were both `1.000022166`; first and last gravity norms were both
`9.803846184 m/s²`. Calibration minimum, maximum, and final values were all
`(0,3,0,0)`. This bounded stationary desktop regression is a PASS for the
device-layer quality gate; it does not establish full calibration, road-dynamic
behavior, sensor fusion with TFMini Plus, or production service integration.

Do not run the confirmed form without reviewing wiring, bus ownership, expected
mode changes, and risks. The complete stage boundary and evidence are in
[the BNO055 stage completion report](docs/BNO055裝置層與實機驗證階段完成報告_2026-08-28.md).
See [the BNO055 architecture document](docs/BNO055軟體裝置層.md).

### BNO055 calibration profiles

The headless BNO055 layer now supports a versioned calibration profile covering
the 22 page-0 offset/radius bytes at `0x55–0x6a`. Profiles contain decoded
signed offsets and radii, fixed identity IDs, firmware revisions, units, power
and target mode, the observed axis map, an operator-supplied sensor label, UTC
creation time, and a SHA-256 over deterministic canonical JSON. They do not
contain or modify the SIC matrix (`0x43–0x54`) and restore never writes axis-map
registers.

The separate `bno055-calibration-profile` command has explicit `export` and
`restore` subcommands. Without `--confirm-hardware` it only prints the complete
plan, returns 2, and performs no profile-file or I2C access:

```bash
bno055-calibration-profile export \
  --sensor-label rear-imu-primary \
  --profile-output /home/topics/.local/state/rear-warning/bno055/profile.json

bno055-calibration-profile restore \
  --sensor-label rear-imu-primary \
  --profile-input /home/topics/.local/state/rear-warning/bno055/profile.json
```

Actual profiles belong outside this repository and must not be committed. A
profile is tied operationally to the current physical module and mounting
orientation, but BNO055 provides no usable unique serial number, so neither the
label nor stored IDs prove it came from the same unit.

The implementation was initially validated only with fake buses and software
tests. On 2026-09-12, the bus-1/address-`0x29` GY-BNO055 completed physical
profile export, secure `0600` storage and schema/checksum loading, a true power
cycle that cleared volatile calibration registers without changing the disk
profile, compatible restore with exact immediate 22-byte read-back, NDOF
readiness and measurement quality, calibration recovery to `(3,3,3,3)` for
about 14.19 seconds, and successful cleanup. The BNO055 firmware changed some
offset/radius registers during subsequent NDOF operation, so permanent runtime
byte equality is not an acceptance criterion. This result does not validate
angle accuracy, road riding, long-duration reliability, TFMini+BNO055 fusion,
or warning-policy integration. See the
[profile format and lifecycle document](docs/BNO055校正設定檔格式與安全生命週期.md).

### 2026-08-31 calibration observation and focused pose follow-up

A bounded 780-second guided desktop session recorded 7,323 formal samples at
9.388 Hz with three startup discards, no read/runtime-state/runtime-data errors,
and successful diagnostic/wrapper cleanup. All four calibration fields ended at
level 3 and were simultaneously observed at level 3 for the final 477.026
seconds. This is an observation of the live calibration state, not validation
of angle accuracy, calibration persistence, profile restore, or behavior after
restart. Its nominal B-side pose remained too close to the flat pose to provide
the intended opposite-direction evidence.

A separate 300-second follow-up used unambiguous Chinese instructions for the
two upright fixture directions. It recorded 2,816 formal samples at 9.383 Hz,
with three startup discards, no data/state/read errors, and successful logging
and cleanup. Four confirmed 20-second observation windows produced mean gravity
vectors `(0.620, 0.070, 9.780)`, `(9.645, 0.147, -1.710)`,
`(-9.389, -0.877, 2.663)`, and `(0.760, -0.040, 9.770) m/s²` for initial flat,
TFMini end up, TFMini end down, and final flat respectively. The upright means
were 172.818° apart and their dominant gravity component changed sign; the
TFMini-down pose no longer resembled the initial flat pose. These are descriptive
mean-vector comparisons, not an angle-accuracy specification or proof of axis
remap/body coordinates. See the
[calibration and pose follow-up report](docs/BNO055校正觀察與姿態補測報告_2026-08-31.md).

The raw logs and the external wrapper tool remain Git-ignored/local evidence and
are not supplied by this repository.

## TFMini Plus and BNO055 time association

The synchronization package associates the two independent sensor streams on a
shared injected monotonic clock. Each timed wrapper's canonical timestamp is
captured by the coordinator after the complete successful device read. The
original `BNO055Measurement.monotonic_timestamp` remains the BNO055 device's
pre-block-read timestamp and is not used for matching. Replayable CSV schema v2
stores it separately as `bno055_measurement_timestamp`; the existing
`bno055_timestamp` remains the canonical read-completed motion timestamp used
for matching and age arithmetic. The two fields are never substituted for one
another. This is causal time association, not mathematical
sensor fusion: TFMini Plus and BNO055 do not sample at exactly the same instant,
and no values are blended or inferred.

For every timed TFMini Plus distance, `SensorSynchronizer` selects only the
latest BNO055 measurement whose capture time is not later than the distance.
One lower-rate motion sample may therefore match several higher-rate distance
samples. The synchronized record preserves both source timestamps and their
age. A future motion sample is rejected; a motion age above the configured
maximum is stale and is excluded from matched statistics. The initial tunable
defaults are a 0.1-second BNO055 interval and 0.2-second maximum age. They have
not been tuned on a road or moving vehicle.

`sensor-sync-diagnostic` is bounded by `--duration` and/or `--max-samples` and
supports the UART, I2C, schedule, age, BNO055 data-ready, and optional CSV
settings documented by its `--help`. Without `--confirm-hardware`, it prints the
complete plan, reports that it would open the UART and write BNO055 mode
registers, returns code 2, and neither loads `serial`/`smbus2` nor creates CSV.
The synchronization CLI's
UART timeout defaults to 0.02 seconds, must be positive, and cannot exceed the
BNO055 interval. The single-thread scheduler reports BNO deadline lateness and
missed periods but does not provide a hard real-time guarantee.

Sampling duration starts only after BNO055 data-ready completes. `--max-samples`
limits successfully committed output records, including both matched and
unmatched records; it is not a request for that many matched records. Rates use
sampling elapsed only. Total elapsed separately includes initialization,
data-ready and cleanup.

CSV output is created only when `--csv-output` is explicit and always uses
exclusive creation; an existing target is never overwritten. Rows preserve the
distance fields, BNO055 Euler/quaternion/linear-acceleration/gravity,
temperature, calibration and runtime state, plus sequence, both raw and
canonical BNO055 timestamps, age and sync status. The named schema/version
constants and the hardware-free `StrictSynchronizedSampleCsvReader` live in
`rear_warning.synchronization`; the reader requires the exact v2 header order
and reconstructs real TFMini Plus, BNO055 and synchronized measurement models.
It rejects malformed/non-finite rows and legacy files that lack the raw BNO055
timestamp rather than guessing it from the canonical timestamp. Unmatched rows
are allowed. The sink and reader share one replay contract covering all six
`SensorSyncStatus` values; every status accepted by the sink has a tested
round-trip through the strict reader, and any row with motion requires
`bno055_measurement_timestamp <= bno055_timestamp`. This is hardware-free model
reconstruction, not evidence of simultaneous hardware sampling, road
validation, or a real Fusion Adapter replay. Unmatched rows do not contribute
to matched age or rate statistics. Normal exit, errors, Ctrl+C and cleanup
failures all attempt to flush and close CSV, UART and BNO055 resources.
If a CSV row write or flush fails, that row is not committed to record or age
statistics. Because a stream can fail after partially writing bytes, the
exclusive-created CSV may remain as diagnostic evidence and is not claimed to
be transactionally atomic.

This layer does not calculate closing speed, time to collision (TTC), distance
filtering, warning state or LED output. It is not connected to `WarningPolicy`
or the physical LEDs. See
[the synchronization architecture document](docs/同步資料採集層.md).

### First bounded dual-sensor capture (2026-08-30)

The first stationary 10-second confirmed capture used `/dev/ttyAMA0`, I2C bus 1,
BNO055 address `0x29`, a 0.02-second UART timeout, a 0.1-second BNO interval and
a 0.2-second maximum motion age. The diagnostic and log pipeline both returned
0. Offline verification found 994 complete, consecutive CSV records, all
matched and all within the existing causal, age, finite-value, quaternion,
gravity and fusion-state contracts. The 994 records used 100 distinct canonical
motion timestamps; they do not represent 994 BNO055 reads. Sampling elapsed was
10.009 seconds, with distance/matched rate 99.310 Hz and runtime BNO rate 9.891
Hz. There were no UART-empty, parser/serial, BNO055 or CSV errors. This historical
file predates schema v2 and lacks `bno055_measurement_timestamp`, so the strict
reader explicitly rejects it; it has not been rewritten or promoted as a full
replay source.

The surrounding interactive script nevertheless returned 1 because its
post-restore UART-holder confirmation did not pass at that time. Later
user-provided read-only checks found `tfmini.service` active/running with its
MainPID holding `/dev/ttyAMA0`, and found BNO055 `OPR_MODE=0x00`; these later
observations are not rewritten into the original log or treated as proof that
the wrapper script itself passed. See the
[first synchronized-capture report](docs/雙感測器同步採集首次實測報告_2026-08-30.md)
for hashes, full offline checks and limitations.
