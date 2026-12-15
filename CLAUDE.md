# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A data repository, not a software project: ~8,700 Flipper Zero infrared remote files (`.ir`), plain text, organized for users to copy onto the Flipper's SD card (`infrared/` folder). There is no build, no package manager, and no test suite. The only automation is a PR linter.

## Layout

`<Device_Type>/<Brand>/[<Series>/]<Brand>_<MODEL>.ir`

- Top-level folders are device categories (`TVs`, `ACs`, `Audio_and_Video_Receivers`, `SoundBars`, `LED_Lighting`, …). Anything that fits nowhere else goes in `Miscellaneous/`.
- `_Converted_/` holds bulk-converted remotes (from CSV, Pronto, IR_Plus sources), organized only by manufacturer under 0-9 / A-Z buckets. It does not follow the category layout above — don't "fix" it to match.
- Some folders contain a `ReadMe.md`, images, or CSVs next to the `.ir` files for context (e.g. region-unlock codes); these are documentation, not data to lint.

## `.ir` file format

```
Filetype: IR signals file
Version: 1
#
# Optional comments: make, model, link, description
#
name: Power
type: parsed
protocol: NECext
address: 82 FF 00 00
command: 12 ED 00 00
#
name: Home
type: raw
frequency: 38000
duty_cycle: 0.330000
data: 985 605 587 589 ...
```

- Each signal is a block separated by a `#` line. `type: parsed` needs `protocol`/`address`/`command` (4 hex bytes each, space-separated); `type: raw` needs `frequency`/`duty_cycle`/`data` (microsecond timings).
- Common protocols: NECext (by far most common), NEC, RC5, Samsung32, Kaseikyo, SIRC/SIRC15/SIRC20, RC6, RCA, RC5X, Pioneer, NEC42.
- `.gitattributes` forces LF line endings for `.ir` and `.txt`. Keep it that way — the Flipper parser is picky.

## Conventions (from README + linter)

- File names: `<Brand>_<MODEL>.ir`, model numbers uppercase (`LG_55UN7300AUD.ir`, not `lg_55un7300aud.ir`, `tv.ir`, or a `.txt` extension).
- Button names should use the standard names so universal remotes can be assembled from them:
  - TVs: `Power`, `Vol_up`, `Vol_dn`, `Ch_next`, `Ch_prev`, `Mute`
  - Audio: `Power`, `Vol_up`, `Vol_dn`, `Next`, `Prev`, `Mute`, `Play`, `Pause`
  - ACs: `Off`, `Cool_hi`, `Cool_lo`, `Heat_hi`, `Heat_lo`, `Dh`
  - LEDs: `Power_off`, `Power_on`, `Brightness_up`, `Brightness_dn`, `Red`, `Green`, `Blue`, `White`
  - Discrete power, where available: `Power_on` / `Power_off`.
- Commit messages loosely follow conventional commits, e.g. `feat: add Samsung QN43Q60AAF`, `chore: ...`, `ci: ...`.

## Linting

CI (`.github/workflows/pr-lint-check.yaml`) runs only on PRs touching `**/*.ir`. It checks out the external linter [darmiel/fff-ir-lint](https://github.com/darmiel/fff-ir-lint) and runs it on the changed files with `.fff-ir-lint.json`; a second workflow (`pr-lint-comment.yaml`) posts the result as a PR comment.

To run it locally (Python 3.10; this mirrors the CI invocation, where `github2` is the output format and `json:<file>` points at a JSON array of paths):

```bash
git clone https://github.com/darmiel/fff-ir-lint /tmp/fff-ir-lint
# list the .ir files to check in a JSON array
echo '["TVs/Samsung/Samsung_QN43Q60AAF.ir"]' > /tmp/changed.json
LINTER_CONFIG=.fff-ir-lint.json python /tmp/fff-ir-lint/main.py github2 json:/tmp/changed.json
```

`.fff-ir-lint.json` defines a `name-check`: per folder glob, it maps regexes of non-standard button names (e.g. `vol +`, `pwr`, `channel down`) to the canonical name the linter will suggest. Note its audio rule targets `Audio_Receivers/*`, which doesn't match the real `Audio_and_Video_Receivers/` folder, so receivers aren't name-checked today.
