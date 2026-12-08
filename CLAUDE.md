# vial-gui (fork with BLE transport)

Fork of upstream Vial GUI (PyQt5 + fbs, Python) that can also configure a Vial keyboard over BLE through the ESP32 "Keyboard Hub" (repo `esp32-ble-keyboard`), via a custom GATT service, in addition to normal USB raw HID. Runs on the CachyOS desktop (Linux/BlueZ).

## Remotes and branches
- `origin` = upstream `vial-kb/vial-gui` (nearly dormant). `fork` = `jonlorentz/vial-gui` (push here).
- Live branch: `cleanup-deps` (ahead of `ble-transport`, which was merged via fork PR #1). Local `main` is stale; do not work on it.
- Never open PRs or push to upstream/origin. BLE work, `vial.sh` and dependency modernisation are fork-only. Merge upstream `origin/main` into `cleanup-deps` when wanted.

## What differs from upstream
- `src/main/python/ble_transport.py` (new): `BLEVialDevice` (drop-in for `hid.device()`) and `scan_ble_vial()`. bleak on an asyncio loop in a daemon thread; scan cache (10 s TTL) and scan lock to avoid BlueZ conflicts. Writes go through `_write_payload()`, which reconnects and retries once.
- `hidproxy.py`: `hid` wrapper routes paths starting `ble:` to `BLEVialDevice`, others to hidraw/hid.
- `util.py`: `find_vial_devices()` appends BLE devices; `is_rawhid()` skips permission checks for `ble:` paths.
- `vial.sh` (new), `requirements.txt` modernised (adds `bleak`).
- UUIDs and `vial:f64c2b3c` serial magic in `ble_transport.py` must match the ESP32 firmware `config.h` (`VIAL_BLE_*_UUID`).

## Run / test
- Launch: `./vial.sh` (creates `.venv`, installs requirements once via `.deps-installed` marker, runs `src/main/python/main.py`). Shell alias `vial`; KDE launcher is `dotfiles/.local/share/applications/vial.desktop`.
- Delete `.venv/.deps-installed` after changing `requirements.txt`.
- Tests (per CI `.github/workflows/test.yml`, not run by me): `pip install -r test-requirements.txt && pytest -v src/main/python/test` inside the venv.
- Upstream README says `fbs run` with Python 3.6; `.python-version` (3.6.0) is a stale upstream leftover. Use a current system python (3.11/3.12 safest for PyQt5 wheels).

## Gotchas
- `vial.sh` must `cd` to its own dir first: fbs resolves the project dir from CWD and KDE launches `.desktop` files with CWD=`$HOME`.
- bleak cannot find an already-connected (non-advertising) device by MAC alone, and the hub uses a random address type. `_connect()` builds a `BLEDevice` with the BlueZ D-Bus path (`/org/bluez/hci0/dev_XX_...`); `dbus-fast` finds connected devices with the Vial service UUID. `BLEVialDevice.close()` must not disconnect the BLE HID link (the keyboard would drop). Those branches are Linux-only (`sys.platform` guarded); macOS is untested (CoreBluetooth gives UUIDs, not MACs).
- Hub drops the GATT link on slot change, causing "Service Discovery has not been performed yet"; the reconnect/retry in `_write_payload()` handles it.
- Hub advertises the Vial UUID in the scan response, so discovery filters need to account for that.
- `QCssParser ... rgb 247, 169, 72, 255` warnings under Plasma 6 are harmless.
- Tell a bluez regression from a GUI bug: bluez 5.87 crashed `bluetoothd` mid GATT service discovery (fixed in 5.88). If `bluetoothd` dies in `journalctl -u bluetooth` when Vial connects, suspect bluez, not this code.
