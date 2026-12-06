# QcomDwc3

USB device and host mode for Qualcomm DWC3 controllers behind Apple's own stacks on iPadOS 27 (24A446).

`QcomDwc3Xdci` derives from the system's `AppleUSBXDCI` and `QcomDwc3Xhci` from `AppleUSBXHCI`. Each supplies what an Apple SoC subclass supplies: the register window, the interrupt, power and the PHYs. `IOUSBDeviceFamily`, `AppleUSBDeviceMux`, `IOUSBHostFamily`, configd's `USBDeviceConfiguration` plug-in and `lockdownd` run unchanged.

## Hardware

SM8550 with a PM8550B eUSB2 repeater, a QMP USB3/DP PHY and a PS5169 retimer. Sequences follow mainline Linux (`dwc3-qcom.c`, `phy-snps-eusb2.c`, `phy-qcom-eusb2-repeater.c`, `phy-qcom-qmp-combo.c`, `ps5169.c`). `QcomEusb2Phy.h` and `QcomQmpUsb3.h` are GPL-2.0-only (`LICENSE`); the rest is BSD-2-Clause-Patent (`LICENSES/BSD-2-Clause-Patent.txt`).

## Roles

UCSI reports the cable partner: a host selects device mode and a peripheral selects host mode. Until UCSI answers, the charger's online value stands in for a host. One role runs at a time, with a core soft reset between roles.

In host mode the device stack asks for no power. The xHCI subclass keeps the controller on while its ports are idle.

## Interfaces

- `qcom_dwc3_bring_up()`, `qcom_dwc3_publish()`: called by the board's USB probe.
- `qcom_dwc3_vbus(int)`: the charger's online value.
- `qcom_ucsi_start()`, `qcom_ucsi_receive()`, `qcom_ucsi_tick()`, `qcom_ucsi_polling()`: UCSI over the charger's GLINK channel.
- `qcom_ucsi_request_data_host()`, `qcom_ucsi_data_host()`: request and observe the host data role for a compatible charger. The DSP owns the power role and PD/PPS contract.
- `qcom_ucsi_connection()`: read connector status and its attachment generation. Connection changes, including coalesced reconnect notifications, advance the generation so the charger can retire the previous authentication exchange.
- Boot argument `usb`: 1 runs the driver, 2 adds register sampling, 3 also takes the controller off the bus and back once.
- Boot arguments `usb-host=<s>` and `usb-back=<s>`: force host mode after a delay, then return to the cable's role.
- `native_usb_stats`: the `[usb]` rows of the boot log (`log-sys=1`).

## Coherence

`AppleUSBXDCI` does no cache maintenance. Stream 0x40 uses its own stage 1 SMMU context with an identity map of DRAM in write-back inner shareable 1 GiB blocks. The shared bypass bank leaves this master non-coherent.

## State

| State | Features |
| --- | --- |
| Working | Enumeration as `05ac:12ab` at 10 Gbps on a USB 3 cable and 480 Mbps on a USB 2 cable, re-enumeration, Trust dialog, pairing with a Mac, lockdown sessions and service start |
| Partial | Host mode: Apple's xHCI stack runs and completes commands; enumerating a peripheral is not verified |
| Not tested | Sustained transfers, app installation, the reverse cable orientation on USB 3 |

## Uke diagnostics (2026-11-15)

The local Uke USB2 candidate reaches WCD939x revision/route checks and AppleUSBDeviceMux configuration, but has not enumerated. Uke diagnostics log the desired/current power state, request result and power-on/off/reset callbacks while retaining the original Apple power state machine. DSTS frame-number bit 3 is excluded from link-change sampling; `sample` is an index and the kernel timestamp is the time reference. This is a diagnostic change with host build verification; the Uke hardware outcome is pending.

The power diagnostic boot returned `kIOPMNotYetInitialized` (8) on the initial cable power request, before configd provided a USB configuration. Later desired power was 4 while current power stayed 0. The next Uke-only candidate keeps this rejected request pending and retries up to five times after PM initialization, power-plane attachment and desired state 4. It logs PM readiness and delegates provider power-tree attachment to IOService. Enumeration remains unverified.

The 8250 deferred-request boot directly confirmed PM initialization, a power-plane parent, and a successful resubmission at 52.35s. Current power remained 0 and the hardware callbacks did not execute through 116.32s. Early rejection is therefore not the complete cause. The next candidate preserves this component byte for byte and adds bounded, class-specific tracing in the device XNU PM series to distinguish registration, parent capability and callback progress.

The comprehensive Uke candidate samples native PM and Apple USB worker waits/stacks, root/controller scalar PM state, per-category trace coverage, eight CPU states and DWC3/SMMU registers in the same boot. Registration/table validation and both PM queues are covered in the consuming device patch. Root cause and enumeration remain unverified; previous missing lines do not establish exhausted trace limits.

The Uke comprehensive readback now establishes a native PM queue stop (40 enqueued, zero dequeued). The consuming XNU repair explicitly marks native PM/root/IRQ/DMA/command/notification event sources active after the linked arm64e classifier was shown to compare identical thunks. Candidate 609e7fb6 is built and paired, unflashed; USB and shared PM behavior still require hardware validation.

Uke609e readback confirms native PM58/58 and power4, with controller reset/event DMA/EP0 established. IRQ/events remain zero. The local session repair reapplies and validates HS session after the external block reset and asserts SS power-present only when the SS PHY runs. It records QSCRATCH pre/post/reset/running, PHY/IRQ and raw versus actual SMMU fault bits through a nominal300-second capture. Twenty-one production lifecycle sanitizer cases and an old-reset negative control pass. The candidate is unflashed; lost post-reset session was not directly logged in609e and USB enumeration remains unverified.

The 2026-11-18 Uke peripheral candidate enables the Cliffs QMP board path with `uke-usb3=1`. The OEM supplies the 167-entry PHY table and GPIO122 hardware orientation. Failed QMP bring-up leaves the controller on the USB2 UTMI path. Host verification includes the final Mach-O table and the prior USB2 bindings. SuperSpeed and cable orientation await device verification.

The 2026-11-18 Uke OTG candidate uses the PMIC GLINK UCSI data-role report and an external Cliffs reset after the old controller has stopped. It retains the hardware lane selection and records GPIO122, QMP port select and LTSSM on changes. The UCSI fixture and host role policy passed on the build host. Peripheral enumeration, reverse orientation and role transitions await Uke hardware verification.

The next Uke candidate selects the QMP lane from the OEM PMIC CC orientation report and uses the Cliffs low-word-first xHCI register order. Host logs record event-ring configuration and IRQ counts. Device verification is pending.

The Uke host-timing candidate matches the OEM Cliffs eUSB2 role initialization and host timing bits. It records Apple root-port creation and read-only PORTSC transitions. The same adapter and keyboard enumerate under the original Uke recovery kernel. Candidate hardware verification is pending.

The 2026-11-18 Uke readback confirms two DP lanes with USB3 and Pin D in both orientations. HDMI hotplug also changes HPD. With `uke-dp-aux=1`, the next candidate applies the shared PHY route through the existing USB role thread after PAN acknowledgment. HPD triggers the board's native AUX DPCD read. The first AUX result and physical video are pending.

The 2026-11-19 Uke readback confirms EDID and two-lane HBR training in both orientations. The board's next candidate starts video on HPD assertion. The role worker keeps the DPTX0 session active while the connector generation and HPD remain valid. HPD IRQ checks link status during the session. Display output awaits hardware verification.


## Uke isochronous completion service

The Uke host timer must run the stock `AppleUSBXHCI::isochronousFilterInterrupt`
before its `isochronousInterrupt` action. The filter drains the isochronous event
ring and publishes pending-completion flags; the action consumes those flags and
completes endpoint work. A real, work-loop-attached `IOFilterInterruptEventSource`
without a provider carries the filter's bounded-work reschedule requests. The
physical IRQ remains owned by the existing primary provider.

The 24A446 consumer names vtable slot 286 with its exact signature and checks
its original arm64e diversity (`0x6a76`). The consumer's
`scripts/check-usb-iso-completion.py` replays the original filter/action against
ring and endpoint boundaries, including the old action-only negative control.
Uke boot `107B6648-6D77-449C-94EE-20B649DB91D2` exposed output endpoint stop
failures and an unmoving isochronous dequeue cursor during playback. The owner
confirmed USB audio discovery; playback with the corrected completion path is
pending device validation.
