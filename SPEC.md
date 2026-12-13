# Soluna — Technical Specification

## overview

single-file JavaScript library for bidirectional conversion between Gregorian (solar) and Chinese lunar calendar dates. exports functions for solar↔lunar conversion, BaZi (八字) four-pillar calculation, time periods (时辰), festival lookup, and 24 solar terms.

supports node.js (CommonJS) and browser (window global).

---

## architecture

```
soluna/
├── bin/
│   └── soluna.js        # CLI wrapper (npx soluna <date>)
├── examples/
│   ├── run.js           # dev runner (3-day view)
│   └── test-ui.html     # browser-based visual test UI
├── legacy/
│   ├── yalunar-legacy.js
│   └── yalunar-legacy-refactor.js
├── test/
│   └── soluna.test.mjs  # node:test suite
├── soluna.js            # entire library, constants, utilities, core, public API
├── soluna.d.ts          # TypeScript type definitions
├── biome.json           # linter/formatter config
├── Makefile             # build/dev targets
├── package.json         # node metadata, npm publish files list
├── CHANGELOG.md         # release history
├── LICENSE.md           # BUSL-1.1 license text
├── ai.txt               # AI-crawler opt-out declaration (RSL, matches BUSL-1.1)
└── robots.txt           # disallows AI-training crawlers
```

### module layout (within soluna.js)

| section | description |
| :--- | :--- |
| constants | `LUNAR_INFO`, stems, branches, zodiac, day/month names, time periods, festivals, solar term data |
| utility functions | date validation, range/input guards, bit-extraction helpers, lunar day formatter |
| time period functions | `getTimePeriod` — maps hour → 时辰 |
| core conversion | `calculateLunarFromSolar`, `calculateSolarFromLunar`, `calculateStemBranch`, `getSolarTermDay` |
| festival lookup | `getSolarFestival`, `getLunarFestival`, `isSanniangShaDay` |
| public API | `solarToLunar`, `lunarToSolar` |
| module export | dual: `module.exports` (CommonJS) and `window.Soluna` (browser global) |

---

## data model

### `LUNAR_INFO` encoding

201-element array of 20-bit hex values covering years 1900–2100.

```
bit 20     : leap month size (1=30 days, 0=29 days)
bits 19–8  : month sizes for M1–M12 (1=30 days, 0=29 days)
bits 4–1   : leap month number (0=none, 1–12=which month has a leap)
```

base date: `1900-01-31` — all day offsets are relative to this.

### public API output shape

both `solarToLunar` and `lunarToSolar` return the same structure:

```javascript
{
  solar:      { year, month, day, weekDay, time: { hour, minute, second } },
  lunar:      { year, month, day, isLeapMonth, monthName, dayName, zodiac },
  stemBranch: { year, month, day, time },           // 干支 names
  baZi:       { year, month, day, hour },           // { stem, branch } per pillar
  timePeriod: { name, zodiac, period, branch, description },
  festivals:  { solar, lunar, sanniangSha },
  solarTerms: '小寒',                               // matched 节气 name, or '' if none
  moonPhase:  { name, nameZh }                      // derived from lunar day
}
```

---

## core algorithms

### solar → lunar

1. compute day offset from base date (`1900-01-31`)
2. subtract full lunar year lengths (from `LUNAR_INFO`) until remainder fits within a year
3. subtract full lunar month lengths (regular + leap month branching) until remainder fits a month
4. remainder + 1 = lunar day; track whether the final month was a leap instance

`LUNAR_INFO` is checked against the Hong Kong Observatory tables: the golden test (`test/fixtures/hko-lunar-months.json`) compares the first day and leap flag of every lunar month 1901-2100 (2474 starts) with soluna, day by day. 1900 has no Observatory table.

### lunar → solar (reverse)

1. sum all lunar year lengths from 1900 to target year
2. sum month lengths for complete months in target year (including any leap month before target)
3. add day offset to base date

### stem-branch (干支) / BaZi

- **year pillar**: `(year - 1900 + 36) % 60`, adjusted back one year if date precedes 立春 (Start of Spring)
- **month pillar**: total months since 1900 base, adjusted using the sectional solar term (Jie) for the current Gregorian month
- **day pillar**: days since unix epoch + fixed offset, mod 60; epoch anchored so 2000-01-01 = 戊午 and 2000-01-07 = 甲子 (Hong Kong Observatory almanac)
- **hour pillar**: derived from day stem index and time branch index using `HourStemIndex = (dayStemIdx % 5 * 2 + hourBranchIdx) % 10`

### solar term day calculation

a solar term is the moment the sun's apparent ecliptic longitude crosses a multiple of 15 degrees (小寒 285, 大寒 300, 立春 315 ... 冬至 270). the longitude comes from the low-accuracy series in Meeus, *Astronomical Algorithms* ch. 25 (about 0.01 degrees, a few minutes of time), and a bisection finds each crossing within a 12-day window. the term's date is the Beijing (UTC+8) calendar date of that instant, the same convention as the Hong Kong Observatory tables.

a term within about 12 minutes of midnight can land on the wrong side, so the 16 such cases in 1901-2100 are corrected in `SOLAR_TERM_FIXES`. the golden test (`test/fixtures/hko-solar-terms.json`) checks all 24 terms for every year 1901-2100 against the Observatory tables: the algorithm alone matches 4784 of 4800 dates, the 16 fixes make it 4800 of 4800. 1900 has no Observatory table; it uses the algorithm alone. results are cached per year and term.

### 子时 boundary

23:00–01:00 is the Rat hour (子时) and belongs to the **next calendar day** in traditional Chinese timekeeping. the conversion shifts the date forward inline when `hour === 23`, before the lunar lookup (no standalone helper).

---

## build and debug

```bash
make install      # npm install
make test         # node --test
make test-watch   # node --test --watch
make run          # node run.js (3-day demo)
make today        # lunar + BaZi for right now
make ui           # open test-ui.html in browser
make clean        # remove node_modules and logs
```

test runner: node:test (built-in). node.js >= 22 required.

### test UI (`test-ui.html`)

browser-based visual verification tool. `make ui` opens it directly.

- **solar to lunar**: pick any date — shows lunar date, zodiac, BaZi pillars
- **lunar to solar**: input lunar date to convert back to Gregorian
- **BaZi grid**: visualises the four pillars with correct solar term-based month pillars

---

## contributing

CI runs on every PR via GitHub Actions:

| check | detail |
| :--- | :--- |
| tests | node:test on Node.js 22, 24 |
| lint | Biome (`npm run lint`) |
| security | CodeQL scanning |
| dependencies | Dependabot automated updates |

pre-PR checklist: `make test` (runs Biome + node:test).

### release flow

```
feature branch
  └── commit changes
  └── update CHANGELOG.md with the new version entry
  └── make release-patch   # x.y.z → x.y.(z+1)  bug fixes
      make release-minor   # x.y.z → x.(y+1).0  new features
      make release-major   # x.y.z → (x+1).0.0  breaking changes
  └── open a PR and merge it to main

main branch (after the merge)
  └── git checkout main && git pull
  └── make release-tag            # tags v<version> and pushes the tag
  └── npm publish --access public # by hand, from the clean main
```

`release-*` run `make test`, bump `package.json`, rebuild `docs/` and push the branch as two commits (the bump, then the rebuilt docs, so the site stamp names a clean commit). they never commit to `main`, and refuse to run on `main`, `master` or a dirty tree. they warn when `CHANGELOG.md` has no entry for the new version.

`release-tag` refuses unless it is on `main`, level with `origin/main`, with a clean tree, `docs/soluna.js` equal to `soluna.js`, and the tag unused. `MAIN_BRANCH=name` overrides the branch name (default `main`).

no workflow publishes: publish to npm by hand after the tag (needs the npm login). an earlier `publish.yml` tried oidc trusted publishing and failed on every tag, so it was removed on 2026-10-07; trusted publishing (node 24 for npm 11.5.1+, a trusted publisher set on npmjs.com) can be added later if wanted.

**rules:**
- run `make release-*` on a branch, once per release; each call makes a new version commit
- merge the release PR before `make release-tag`
- run `npm publish` locally after the tag is pushed

---

## decisions

| decision | choice | why |
| :--- | :--- | :--- |
| single-file library | `soluna.js` for all code | library is self-contained domain math with no external dependencies; splitting would add indirection without benefit at this scale |
| lookup table for lunar data | `LUNAR_INFO` hex array | precomputed data from established sources (1900–2100); astronomical recalculation would be far more complex and error-prone for a utility library |
| functional paradigm | pure functions, no mutation | easier unit testing; each conversion step is independently verifiable; immutable inputs prevent subtle date mutation bugs |
| solar term calculation | sun longitude (Meeus ch. 25) with bisection, plus a 16-entry fix list | matches the Hong Kong Observatory dates for 1901-2100 (the old ±1 day formula matched about 55 percent); a full VSOP87 series is not needed for date-level pillar boundaries |
| dual export | CommonJS + browser global | maximises compatibility without a build step or bundler dependency |
| linter | Biome over ESLint | single devDependency, zero config overhead, handles lint + format + import sorting; ESLint plugin ecosystem not needed for plain JS |
| test runner | node:test over AVA | zero devDependencies; built into Node 22+; sufficient for pure synchronous computation tests |
| input validation | reject out-of-range years/dates | LUNAR_INFO covers 1900-2100; outside it the lookup silently produced wrong dates, so public APIs now throw a RangeError rather than serve garbage |

---

## complexity score

| dimension | score | notes |
| :--- | :--- | :--- |
| overall | 3 / 5 | single-file but non-trivial calendar domain math |
| data layer | 2 / 5 | hex lookup table; decoding is straightforward bit manipulation |
| conversion core | 3 / 5 | iterative day-counting with leap month branching |
| stem-branch / BaZi | 4 / 5 | multi-layer cross-referencing across solar term boundaries |
| festival lookup | 1 / 5 | static map keyed by MMDD string |
| time periods | 1 / 5 | simple hour-range matching with midnight-span special case |

---

## roadmap

### near term

- [x] `[soluna]` day pillar is empty before 1970 (fixed on this branch; release and re-vendor still to do): in `soluna.js` the stem-branch function takes `dayOffset % 60` where `dayOffset = Math.floor(Date.UTC(...) / MILLISECONDS_PER_DAY) + 17`, which is negative before about 1969-12-15, and JS `%` keeps the sign, so the stem and branch lookups return undefined and `baZi.day` (and the hour pillar built on it) comes back as `{}`; the year and month pillars are fine. fix with a non-negative modulo (`((n % 60) + 60) % 60`), check `yearIdx` and `monthIdx` for the same pattern, add tests with pre-1970 dates checked against an independent source, then cut a release so consumers can re-vendor (the forest origin app vendors a copy). found 2026-10-10 while testing the app almanac prototype `[easy]`
- [ ] `[soluna]` fix npm publish files list: `package.json` `files` references `LICENSE`, actual file is `LICENSE.md`, so license text is silently omitted from the published npm package `[easy]`
- [ ] `[soluna]` remove dead `.eslintrc.json`: leftover from before the Biome switch, no eslint devDependency, unused by CI or Makefile `[easy]`
- [ ] `[soluna]` cut a patch release for the day-pillar epoch fix: `[Unreleased]` in CHANGELOG.md has the fix already merged to main, but `package.json` and the latest tag are still at 2.6.0, so npm installs still get the wrong day/hour pillars `[easy]`
- [x] `[soluna]` higher-precision solar terms (done on this branch: sun-longitude calculation, golden test against the Observatory tables; release and re-vendor still to do; time-of-day precision is still about 12 minutes, so a sub-minute series is a later idea): replace the ±1 day formula (or extend `SOLAR_TERM_INFO` past 2099) with VSOP87-derived or precomputed term dates, since 立春/节 boundaries set the year and month pillars; add golden-data tests against known 立春 dates `[hard]`
- [x] `[soluna]` moon phase (月相) — astronomical primitive derived from lunar day `[medium]`

### ideas

- [ ] `[soluna-go]` Go port of the soluna library — expose the same public API (`SolarToLunar`, `LunarToSolar`, `GetSolarTermsForYear`) as a native Go module; zero CGo, pure Go, suitable for server-side and FFI/gRPC use `[hard]`

### done

- [x] `[soluna]` input validation: reject years outside 1900-2100 and out-of-range month/day in `solarToLunar` / `lunarToSolar` with a `RangeError` `[easy]`
- [x] `[soluna]` remove dead code: unused `adjustForTimeZodiac` helper and unread `dayOffset` field on `TIME_PERIODS` `[easy]`
- [x] `[soluna]` npm publish pipeline via GitHub Actions — prerequisite for consumers to `npm install` the library `[easy]`
- [x] `[soluna]` add linter — Biome chosen over ESLint; `biome.json` config, wired into `make test` and CI `[easy]`
- [x] `[soluna]` solar terms support: `getSolarTermsForYear(year)` helper returning all 24 term dates, and populate the `solarTerms` field in API output (currently empty string) `[medium]`
- [x] `[soluna]` expand test coverage for stem-branch / BaZi pillar accuracy across edge-case years `[medium]`
- [x] `[soluna]` validate leap month input in `lunarToSolar` (guard against invalid leap month for years with no leap) `[easy]`
- [x] `[soluna]` tradition tagging: annotate each festival entry with one or more tradition tags (`public`, `buddhist`, `taoist`, `folk`) and expose a filter option on `solarToLunar` / `lunarToSolar` to include only the requested traditions in the `festivals` output `[medium]`
- [x] `[soluna]` TypeScript type definitions (`soluna.d.ts`) for consumer projects `[easy]`
- [x] `[soluna]` timezone-aware mode (currently assumes local time; could accept explicit UTC offset) `[hard]`
- [x] `[soluna]` CLI wrapper (`npx soluna <date>`) for quick lookups `[medium]`
