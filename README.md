# Fix battery percentage on Samsung Galaxy Book S (Intel Lakefield) on Linux

Tested on Ubuntu MATE, kernel 7.3. Should work on other Ubuntu-based distros.

## Problem

The battery does not appear in `/sys/class/power_supply`, so no percentage is shown. The battery device `BAT1` declares an ACPI dependency on the Intel EC-Lite device, which depends on the Intel Sensor Hub. There is no ISH firmware for Lakefield in linux-firmware, so the ISH never starts, EC-Lite never starts, and the battery is never initialized.

The battery methods have a fallback path that reads data via the `GSSM` SMI call, so the battery can work without EC-Lite if the dependency is removed and the `_BST` method is patched to read fresh data instead of values cached at boot.

## Limitation

The percentage is correct at boot but does not update live. The firmware does not refresh battery data without EC-Lite, so the value only changes after a reboot. The AC adapter state is frozen the same way.

## Steps

### 1. Dump and decompile the DSDT

```bash
sudo apt install -y acpica-tools cpio
sudo acpidump -b
iasl -d dsdt.dat
```

### 2. Patch the DSDT

```bash
cp dsdt.dsl dsdt-mod.dsl
python3 - <<'EOF'
s = open('dsdt-mod.dsl').read()
i = s.index('Device (BAT1)')
j = s.index('Name (_DEP', i)
k = s.index('})', j) + 2
s = s[:j] + s[k:]
old = """                Else
                {
                    Local0 = BBST /* \\_SB_.BBST */
                    Local1 = BBPR /* \\_SB_.BBPR */
                    Local2 = BBPV /* \\_SB_.BBPV */
                    Local3 = BBDV /* \\_SB_.BBDV */
                    Local4 = BBRC /* \\_SB_.BBRC */
                }"""
new = """                Else
                {
                    Local5 = GSSM (0xF0, Zero)
                    CreateWordField (Local5, Zero, NRC1)
                    CreateWordField (Local5, 0x02, NPR1)
                    CreateWordField (Local5, 0x04, NPV1)
                    Local6 = GSSM (0xF0, One)
                    CreateWordField (Local6, Zero, NDC1)
                    CreateWordField (Local6, 0x02, NFC1)
                    CreateWordField (Local6, 0x04, NDV1)
                    CreateWordField (Local6, 0x06, NST1)
                    Local0 = NST1
                    Local1 = NPR1
                    Local2 = NPV1
                    Local3 = NDV1
                    Local4 = NRC1
                }"""
assert old in s, "_BST fallback branch not found"
s = s.replace(old, new)
s = s.replace("                ^^ECLT.ECLC (One, Zero, Zero, 0x08)\n                PKG1 [Zero]", "                PKG1 [Zero]")
open('dsdt-mod.dsl','w').write(s)
print("OK")
EOF
```

### 3. Bump the OEM revision and compile

The kernel only replaces a table if the OEM revision is higher than the original, so bump it by one:

```bash
sed -i 's/0x01072009/0x0107200A/' dsdt-mod.dsl
iasl -tc dsdt-mod.dsl
```

Compilation should finish with 0 errors. Warnings are fine.

### 4. Install as ACPI table override via initrd

```bash
mkdir -p kernel/firmware/acpi
cp dsdt-mod.aml kernel/firmware/acpi/dsdt.aml
find kernel | cpio -H newc --create > acpi_override.img
sudo cp acpi_override.img /boot/
echo 'GRUB_EARLY_INITRD_LINUX_CUSTOM="acpi_override.img"' | sudo tee -a /etc/default/grub
sudo update-grub
sudo reboot
```

Secure Boot must be disabled, otherwise the kernel may refuse the ACPI table override. Check with `mokutil --sb-state`.

### 5. Verify

```bash
ls /sys/class/power_supply
cat /sys/class/power_supply/BAT1/capacity
upower -d
```

You should see `ADP1` and `BAT1`, and a percentage value.

## Undo

Remove the `GRUB_EARLY_INITRD_LINUX_CUSTOM` line from `/etc/default/grub`, run `sudo update-grub`, and reboot. The override survives kernel updates because it is loaded by GRUB, not embedded in the kernel initrd.
