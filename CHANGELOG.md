# Changelog

All notable changes to this project will be documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

---

## [2.6.3] - 2026-12-13

### Fixed

- **Lunar month boundaries now match the Hong Kong Observatory for 1901-2100.** Nine `LUNAR_INFO` year words disagreed with the Observatory tables, so 14 lunar month starts were wrong. In 1933, 1954, 1956, 1978, 1996 (twice), 2057, 2089 and 2097 a new moon close to midnight put the month start one day off (for example 1996-07-15 is 五月三十, not 六月初一). In 2033 the leap month was wrong: it is 閏十一月 from 2033-12-22, not 閏七月 (the "2033 problem"), so 2033-08-25 to 2034-01-19 shift month (for example 2034-01-06 is 閏十一月十六, not 十一月十六). A golden test checks every gregorian day 1901-2100 against the first day and leap flag of every lunar month in the Observatory tables (`test/fixtures/hko-lunar-months.json`, 2474 month starts). Year and month pillars are unaffected; they follow solar terms.

---

## [2.6.2] - 2026-10-11

### Changed

- **Solar term dates are now computed from the sun's position instead of a ±1 day formula.** The apparent ecliptic longitude (Meeus, Astronomical Algorithms ch. 25) is solved by bisection for each 15-degree crossing, and the date is the Beijing (UTC+8) calendar date. A golden test checks all 24 terms for every year 1901-2100 against the Hong Kong Observatory tables (the old formula matched about 55 percent; now 100 percent, with 16 near-midnight cases in a fix list). This moves year and month pillar boundaries on the days where the old formula was a day off, for example 立春 2024 is Feb 4, not Feb 3.

### Fixed

- **Day pillar was empty before 1970-01-01 minus 17 days (about 1969-12-15).** The stem-branch index used JS `%`, which keeps the sign of the dividend, so earlier dates produced a negative index and `baZi.day` came back as `{}` (the hour pillar built on it too). The year, month and day indexes now use a non-negative modulo. Tests cover every day from 1900-02-01 to 1970-02-01 (each pillar one place after the last) and the anchors 1949-10-01 = 甲子 and 1969-12-15 = 甲子.

---

## [2.6.1] - 2026-07-25

### Fixed

- **Day pillar (日柱) off by 16 positions in the sexagenary cycle.** The day stem-branch used a wrong epoch (anchored 2000-01-01 to 甲戌); every day pillar, and the hour pillar derived from it, was 16 cycle positions ahead of the true value. Corrected the offset so 2000-01-01 = 戊午 and 2000-01-07 = 甲子, matching the Hong Kong Observatory almanac. This changes day/hour pillar output for all dates; year and month pillars are unaffected

### Added

- Input validation: `solarToLunar` and `lunarToSolar` now throw a `RangeError` for years outside the supported 1900-2100 range, and for out-of-range month/day arguments, instead of silently returning incorrect dates
- Day pillar golden-data tests cross-checked against the Hong Kong Observatory almanac, plus a 60-day continuity test guarding the day-cycle epoch against off-by-N regressions
- `moonPhase` field in `solarToLunar` and `lunarToSolar` output — `{ name, nameZh }` derived from the lunar day, covering all 8 standard phases (朔, 娥眉月, 上弦月, 盈凸月, 望, 亏凸月, 下弦月, 残月)

### Removed

- Dead code: unused `adjustForTimeZodiac` helper and the unread `dayOffset` field on `TIME_PERIODS`; the 子时 (23:00) day rollover is handled inline in `solarToLunar`

---

## [2.6.0] - 2026-05-04

### Changed

- removed automated npm publish from GitHub Actions; publish is now manual (`npm publish` after tagging)
- added `make release` and `make publish` targets to `Makefile` to guide the release flow

---

## [2.5.0] - 2026-05-03

### Added

- npm publish GitHub Actions workflow (`release.yml`) with OIDC trusted publishing support
- `make release` target for version bumping and tagging

### Fixed

- multiple CI patches (2.5.1–2.5.11) resolving OIDC token injection, registry-url conflicts, and `package-lock.json` inclusion in release commits

---

## [2.4.0] - 2026-05-03

### Added

- `bin/soluna.js` CLI entry point — run `npx soluna [YYYY-MM-DD]` or `soluna [YYYY MM DD]` for quick lookups from the terminal
- outputs solar date, lunar date, zodiac, BaZi pillars, solar term, and festivals
- registered in `package.json` `bin` field; included in npm published files

---

## [2.3.0] - 2026-05-02

### Added

- `utcOffset` option on `solarToLunar` and `lunarToSolar` — accepts a fixed UTC offset in hours (e.g. `8` for CST, `-5` for EST); when provided, the `Date` argument is interpreted at that offset instead of the runtime's local timezone
- `getComponents(date, utcOffset)` internal helper for timezone-safe component extraction
- `getTimePeriodForHour(hour)` internal helper; `getTimePeriod` delegates to it so 子时 detection also respects `utcOffset`
- `utcOffset?: number` field added to `FestivalOptions` in `soluna.d.ts`

---

## [2.2.0] - 2026-05-02

### Added

- `soluna.d.ts` — full TypeScript type definitions for all exported functions and return types
- `types` field in `package.json`; `soluna.d.ts` added to the published file list
- Types cover: `CalendarResult`, `BaZi`, `StemBranch`, `TimePeriod`, `Festival`, `Festivals`, `LunarDate`, `SolarDate`, `SolarTerm`, `LunarInfo`, `SolarInfo`, `FestivalOptions`, `Tradition`
- Function overloads for both Date-form and numeric-form signatures of `solarToLunar` and `lunarToSolar`

---

## [2.1.0] - 2026-05-02

### Added

- `getSolarTermsForYear(year)` — returns all 24 solar terms for a given Gregorian year as `{ nameZh, month, day }` objects; exported from CommonJS and `window.Soluna`
- `solarTerms` field in `solarToLunar` and `lunarToSolar` output — populated with the Chinese name of the solar term if the date falls on one, otherwise empty string
- Expanded BaZi / stem-branch edge-case tests: Li Chun year-boundary, Jie month-boundary, day-pillar continuity, century-formula boundary, and 60-year cycle verification (49 tests total)

---

## [2.0.0] - 2025-01-01

### Changed

- Renamed project from `yalunar` to `soluna`
- Rewrote library as a single zero-dependency file (`soluna.js`)
- Replaced AVA test runner with `node:test` (zero dev dependencies beyond Biome)
- Added Biome linter; wired into `make test` and CI

### Added

- `solarToLunar` / `lunarToSolar` public API with full BaZi (四柱) four-pillar calculation
- Solar and lunar festival lookup including Buddhist, Taoist, and folk traditions
- Time period (时辰) calculation
- San Niang Sha (三娘煞) inauspicious day detection
- CommonJS and browser (`window.Soluna`) dual export
