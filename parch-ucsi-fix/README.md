# parch-ucsi-fix

Workaround for hard kernel panics caused by the `ucsi_acpi` driver on
HP Victus laptops (reported on **Victus 15-fa2xxx, board 8DCD, BIOS
F.07 03/04/2026**) running Parch Linux with kernel
`linux-lts 6.18.65-1-lts`.

## Symptom

The machine randomly hard-freezes, typically after suspend/resume or a
USB Type-C device change, and the screen fills with the new kernel
DRM-panic blue screen:

```
ucsi_acpi USBC000:00: possible UCSI error: ...
INFO: task ... blocked for more than 120 seconds
workqueue: ucsi_acpi_usbc000:00 ...
Kernel panic - not syncing: ...
```

Because the panic kills the box before journald can flush anything,
almost no trace survives in the journal — the crash looks like a
sudden power loss (a "silent crash"). The observed side-effects of the
repeated forced power-offs on this firmware are BIOS setting resets
/boot-order loss, which is why users perceived it as "Arch wiped my
BIOS".

## Evidence (Parch Linux, kernel 6.18.65-1-lts, 2026-12-08)

* five unclean shutdowns recorded by `last -x` within one day,
  each ending in `crash`, with normal userspace in the last journal
  lines (no OOM, no thermal, no MCE);
* a photograph of the live DRM-panic screen showing the UCSI error
  flood and 120-second hung-task reports above a
  `Kernel panic - not syncing` banner;
* zero `fwupd`/firmware-update activity in the journal and an
  unchanged DMI BIOS string (`F.07`) across all boots — the firmware
  was not touched by Linux;
* the same UCSI device also fails under Windows
  (`UCM-UCSI ACPI Device`, Code 43) on a range of HP models.

## What this package does

Installs one vendor drop-in:

```
/usr/lib/modprobe.d/parch-ucsi-fix.conf
```

containing:

```
blacklist ucsi_acpi
install ucsi_acpi /bin/true
```

* `blacklist` stops udev's modalias-driven autoload, and
* `install ... /bin/true` neutralizes any explicit or
  dependency-driven load attempt.

## Known trade-offs

* USB-C **PD role switching** and **DP-over-UCSI negotiation** will not
  work while the workaround is active.
* Charging and plain USB data over Type-C keep working, because the EC
  and the dwc3/xhci controllers handle them independently of UCSI.

## Removing the workaround

```
sudo pacman -R parch-ucsi-fix      # file is dropped automatically
```

## Proper fixes (tracking)

* firmware side: HP BIOS update fixing the UCSI PPM implementation;
* kernel side: tolerate the offending firmware timing in
  `drivers/usb/typec/ucsi/`. This package only buys users time.
