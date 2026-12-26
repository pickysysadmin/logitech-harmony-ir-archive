# Contributing

## What this archive is

This is a mirror of what Logitech holds in its Harmony database, and nothing else. It
is not a community IR database that uses Logitech's as a starting point.

Everything under `devices/`, `codesets/` and `protocols/` is generated from
Logitech's own responses, so you can trust that anything you find there is what
Logitech served. Adding codes from other sources would break that, however good the
codes are.

## Reporting a missing device

If Logitech has a device and this archive doesn't, I want to know. It has happened
before: [one report](https://github.com/pickysysadmin/logitech-harmony-ir-archive/issues/2)
of a missing Yamaha receiver uncovered a bug in my capture that had skipped about
2,000 devices.

I can only fix these while Logitech's servers are still up, so please don't sit on it.

1. **Check that it's missing here.** Look it up with `index.html` (see
   [Looking something up](README.md#looking-something-up)). Try other spellings of the
   manufacturer and model, because names are kept exactly as Logitech spells them.
2. **Check that Logitech has it.** Search Logitech's
   [compatibility list](https://support.myharmony.com/en-us/compatibility), or look
   for it in the Harmony app or MyHarmony software.
3. **[Open a missing device report](https://github.com/pickysysadmin/logitech-harmony-ir-archive/issues/new?template=missing-device.yml).**

Report a device that is listed here with no commands, or with fewer than Logitech
gives you, the same way. About 18,500 devices are empty in Logitech's own catalogue,
so some of these will turn out to be correct.

I'll search Logitech's API for the device. If it's there, I'll add it, and check
whether the same problem hid anything else. If it isn't, I'll say so and close the
issue.

## Devices Logitech never had

Codes you captured or learned yourself are out of scope here, including commands you
taught to your own Harmony remote. Please don't let them go to waste, though. These
community databases take submissions, and both
[harmony-ng](https://github.com/Harmony-NG/harmony-ng) and
[Harmony Hub Control](https://github.com/schlambos/harmony-hub-control) can import
from them:

- [Flipper-IRDB](https://github.com/Lucaslhm/Flipper-IRDB): any kind of device, as
  Flipper Zero `.ir` files.
- [irdb](https://github.com/probonopd/irdb): any kind of device, as CSV files of
  decoded protocol, device and function numbers.
- [SmartIR](https://github.com/smartHomeHub/SmartIR): mostly air conditioners, plus
  TVs, fans and lights, for Home Assistant.

If you want your codes to be usable in those apps, pick Flipper-IRDB or irdb.

If you're using harmony-ng, you can also submit your codes to them as a
[device template](https://github.com/Harmony-NG/harmony-ng-plugins/tree/main/devices).

## Pull requests

Pull requests are welcome for the lookup page (`index.html`), the `rehydrate` scripts
and the documentation.

Please don't open one that adds or edits files under `devices/`, `codesets/` or
`protocols/`, or that changes `index.json` or `manifest.json`. They are generated, so
a data fix has to be made in the process that builds them. If something in the data
looks wrong, such as a Pronto string that doesn't match its keycode, open an issue
with the file path and what you expected.

The GitHub repository is a mirror of my own Git server. I merge accepted pull requests
there and the result syncs back to GitHub, with you still credited as the author.
