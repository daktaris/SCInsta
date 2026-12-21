# Stratix patches (for building with Xcode 27 and streaming from an Xbox console)

Apply from your stratix checkout (each one applies cleanly to upstream `main`):

    git apply /path/to/stratix-metalfx-tvos27.patch
    git apply /path/to/stratix-xhome-null-errordetails.patch
    git apply /path/to/stratix-xhome-provisioned.patch
    git apply /path/to/stratix-l3r3-passthrough.patch

| Patch | What it fixes |
|---|---|
| `stratix-metalfx-tvos27.patch` | Build errors with Xcode 27 (MetalFX is tvOS 27.2+ in the new SDK). Includes the `import MetalFX` fix. |
| `stratix-xhome-null-errordetails.patch` | "State poll error: Decode failed" when connecting to a console. |
| `stratix-xhome-provisioned.patch` | Stuck on "Provisioning", then "Timed out waiting for ReadyToConnect". |
| `stratix-l3r3-passthrough.patch` | Pressing L3+R3 together never reached the game. The overlay now opens with Play/Pause on the Siri Remote only. |

Not included: the `LiveUpscaleCapabilityProbe.swift` edits (made by hand) and the
debug change in `XCloudAPIClient.swift` that shows the server reply in errors.

Upstream PR nafields/stratix#16 covers the first three fixes.
