# jigworks-demo-esp-idf

An ESP-IDF app with a [Jigworks](https://github.com/jigworks-dev/jigworks) plan, for the
ESP32-C3:

* **smoke**: flash the app, check it boots, and check a CRC computed on the board matches the
  host's;
* **unit**: the `checksum` component's Unity tests (`test/`), run on the board, each recorded as
  its own result;
* gates: every test passes, and the app's ROM grows by at most 5%.

## Run it

You need ESP-IDF v6.1 (`$IDF_PATH`, or `~/esp/esp-idf`, installed with `./install.sh esp32c3`),
`pip install "jigworks[hardware]"`, and a bench inventory with an ESP32-C3 station. Then:

```sh
jigworks check
jigworks run --builds-only      # builds the app and the test app; no board needed
jigworks run                    # builds, then runs both tests on a board
```

See [ESP-IDF projects](https://jigworks-dev.github.io/jigworks/esp-idf/) for how Jigworks builds,
flashes and tests ESP-IDF projects, and the
[quickstart](https://jigworks-dev.github.io/jigworks/quickstart/) for setting up a bench.

## Layout

| Path | What |
| --- | --- |
| `main/` | The app: a console that answers `crc <text>` |
| `components/checksum/` | CRC-16/CCITT-FALSE, used by the app and tested by `test/` |
| `test/` | Unity test app for the components (ESP-IDF's unit test layout) |
| `tests/hil/` | Jigworks hardware tests |
| `jigworks.yaml` | The Jigworks plan |

Apache-2.0, like Jigworks.
