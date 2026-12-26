# KernelSU v3.3.2 temporary root — SM-X800 (tested)

Tested on a Samsung Galaxy Tab S8+ (SM-X800, `gts8pwifi`) with:

- Android 16 / One UI 8.0
- Build `BP2A.250605.031.A3.X800ZCSBEZK3`
- Android security patch `2026-10-05`
- Kernel `5.10.252-android12-9-2810866-abX800ZCSBEZK3` (KMI `android12-5.10`)
- KernelSU manager **v3.3.2 (32767-7)**, kernel LKM **32767-7**, UAPI **7**

The generic KernelSU entry in `support/kernelsu-generic.json` is the
**v3.3.2 no-patch-text Samsung KDP/RKP/DEFEX** daemon for `android12-5.10`
(built against DDK 5.10.252), sha256
`d1d91e98ce8dcb82c75c1c1945c8893161aa77d8f134515a7fd3b7f1047a16bf`.

## Use in Root My Galaxy Next

1. **Settings → Payload Management → Payload Sources**.
2. Add `xiaomo-666/Root-My-Galaxy-Payloads`, branch `main`.
3. Disable the default `rushiranpise/...` and `BuSung-dev/...` sources so this
   one is the only enabled source.
4. Install KernelSU **v3.3.2 / 32767** manager (or let the app install it).
5. Reboot, then open Root My Galaxy Next → **DirtyFrag → KernelSU · Generic payload**.
6. If the app says `This boot is already hooked`, reboot again and run on a clean boot.
7. Open KernelSU: manager should be **3.3.2**, kernel **3.3.2-7**.

Temporary root is per boot; a reboot removes it. The Generic payload is for
devices whose KMI is `android12-5.10`; other supported models should use their
own device entry in `support/targets-v3.json`.
