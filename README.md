# WiFi Speed Manager V2

A lightweight Android WebView app for planning fixed download/upload allocations for up to five devices.

## Build
The GitHub Actions workflow in `.github/workflows/main.yml` builds a debug APK. Open **Actions**, select **Build WiFi Speed Manager APK**, and download the `WiFiSpeedManager-V2-debug` artifact after a successful run.

## Important limitation
This first clean rebuild is a local dashboard/planner. It saves settings on the phone; it does not yet apply Mbps limits to the D-Link DSL-2730U V2. Router-side enforcement must be independently verified before treating the sliders as actual network controls.
