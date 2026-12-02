# Changelog

## 0.1.5 — 2026-12-02

### Changed

- `axis` reads a signed 16-bit count with `bits.sign_extend` over `bytes.read_u16_le`, in place of devices-nv's `dev_sign_extend` over shifts.  No signature and no answer changed.  The package needs novo 0.26.7 or later, whose reader over a `Vec[u8; N]` links no larger than the shifts on a device.
- The package has no device program of its own.  A probe that attaches the part, brings it up and reads a sample, built in a scratch package, is 10,656 bytes before and 10,616 after on nrf52840-dk, and 9,932 before and 9,900 after on nrf52-qemu.

## 0.1.4 — 2026-11-29

The package asks for devices-nv ^0.4.1, which holds the bus set-up and the interrupt-level read that the package wrote for itself.

### Changed

- `start` sets the bus up with `dev_bus.wiring_spi_setup` and `irq_level_of` reads the line with `dev_bus.wiring_irq_level`.  No signature and no answer changed.  The package has no device program of its own, so there is no image size to compare.

## 0.1.3 — 2026-11-23

The package asks for embedded-hal-nv ^0.4.0 (was ^0.2.1) and devices-nv ^0.4.0 (was ^0.3.2), the minor of both trait packages that the other drivers and the board packages ask for, so one version of each serves a program that takes this package beside any of them.  Under the older ranges, a program that named this package and a driver on 0.4 stopped with "no version of 'embedded-hal-nv' satisfies every requirement".

No signature of the package changed.  `GyroRange` of devices-nv 0.4.0 has five values more, and `fs_of_range` answers -1 and `micro_dps_per_lsb` 0 for those the part lacks, `GyroRange15dps`, `GyroRange31dps`, `GyroRange62dps`, `GyroRange125dps` and `GyroRange4000dps`; `gyro_set_range` refuses them without a bus access, as it refuses ±1000 dps.

The STM32F3DISCOVERY's `tests/imu_probe.nv`, which drives this driver and lsm303agr-nv through the board's devices block, builds against the package: flash 39,076 B before and 40,944 B after, the growth being devices-nv 0.4.0's traits in the probe's image.

## 0.1.2 — 2026-10-28

The dependency requirement is raised: `devices-nv` from ^0.2.0 to ^0.3.2.  The newest version of each builds with no migration warning under the 0.22.0 compiler, and the older one drew E2050, E2052 or E2055 warnings into this package's build.  The tests and the magnetometer wiring carry the new `en` field of `DeviceWiring`, which devices-nv 0.3 added.  No signature and no behaviour changed.

## 0.1.1 — 2026-10-25

A call that passes a variable to a `var` parameter now writes the `var` marker, which the 0.21.1 compiler asks for (E2050).  The package needs Novo 0.21.1 or later.  No signature and no behaviour changed.

## 0.1.0 (2026-10-08)

The first release: a driver for ST's L3GD20 three-axis gyroscope, and the
register-compatible I3G4250D, on an SPI bus.

- `L3gd20`, the type a board's device table builds from its wiring,
  implementing devices-nv's `Gyroscope` and `Identifiable` (WHO_AM_I
  0xD4 or 0xD3), with its own methods for the bring-up, the sample
  rate, the data-ready line's level and register access.
- The register access as functions over any `SpiBus` and `GpioOut`,
  which the type's methods call.
- The host suite runs the functions over a double of the part's
  register file and the type's methods over the host's board handles.
