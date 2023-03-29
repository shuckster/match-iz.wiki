# `match-iz` 🔥 docs

```js
import { match, when, otherwise } from 'match-iz'
```

Scroll down for:

- [Pattern-helper Cheatsheets](#pattern-helper-cheatsheets)
- [Installation / Imports](#installation--imports)

Pages in this documentation:

- [Core Library](https://github.com/shuckster/match-iz/wiki/Core-Library)
- [Core Pattern-helpers](https://github.com/shuckster/match-iz/wiki/Core-Pattern-helpers)
- [Date Pattern-helpers](https://github.com/shuckster/match-iz/wiki/Date-Pattern-helpers)
- [Regular Expression Matching](https://github.com/shuckster/match-iz/wiki/Regular-Expression-Matching)
- [Some Examples](https://github.com/shuckster/match-iz/wiki/Some-Examples)

## Pattern-helper Cheatsheets

Follow the links in the headers for example usage.

### Core Pattern-helpers

```js
import { gt, lt, startsWith, ...etc } from 'match-iz'
```

| [Numbers](https://github.com/shuckster/match-iz/wiki/Core-Pattern-helpers#numbers) | [Strings](https://github.com/shuckster/match-iz/wiki/Core-Pattern-helpers#strings) | [Strings/Arrays](https://github.com/shuckster/match-iz/wiki/Core-Pattern-helpers#strings--arrays) | [Arrays](https://github.com/shuckster/match-iz/wiki/Core-Pattern-helpers#arrays) | [Truthiness](https://github.com/shuckster/match-iz/wiki/Core-Pattern-helpers#truthiness) | [Primitives](https://github.com/shuckster/match-iz/wiki/Core-Pattern-helpers#primitives) | [Negation](https://github.com/shuckster/match-iz/wiki/Core-Pattern-helpers#negation) | [Combinators](https://github.com/shuckster/match-iz/wiki/Core-Pattern-helpers#combinators) |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `gt(n)`                                                                            | `startsWith('s')`                                                                  | `includes(o)`                                                                                     | `some(...)`                                                                      | `empty`                                                                                  | `isArray`                                                                                | `not(...)`                                                                           | `allOf(...)`                                                                               |
| `lt(n)`                                                                            | `endsWith('s')`                                                                    | -                                                                                                 | `every(...)`                                                                     | `falsy`                                                                                  | `isDate`                                                                                 | -                                                                                    | `anyOf(...)`                                                                               |
| `gte(n)`                                                                           | -                                                                                  | -                                                                                                 | -                                                                                | `defined`                                                                                | `isFunction`                                                                             | -                                                                                    | `firstOf(...)`                                                                             |
| `lte(n)`                                                                           | -                                                                                  | -                                                                                                 | -                                                                                | `truthy`                                                                                 | `isNumber`                                                                               | -                                                                                    | `lastOf(...)`                                                                              |
| `inRange(x,y)`                                                                     | -                                                                                  | -                                                                                                 | -                                                                                | `eq(obj)`                                                                                | [`isPojo`](https://google.com/search?q=javascript+pojo)                                  | -                                                                                    | `includedIn(...)`                                                                          |
| -                                                                                  | -                                                                                  | -                                                                                                 | -                                                                                | `deepEq(obj)`                                                                            | `isRegExp`                                                                               | -                                                                                    | `hasOwn(...)`                                                                              |
| -                                                                                  | -                                                                                  | -                                                                                                 | -                                                                                | -                                                                                        | `isString`                                                                               | -                                                                                    | `isStrictly`                                                                               |
| -                                                                                  | -                                                                                  | -                                                                                                 | -                                                                                | -                                                                                        | `instanceOf`                                                                             | -                                                                                    | -                                                                                          |

### Date Pattern-helpers

```js
import { isHour, isDay, isTime, ...etc } from 'match-iz/dates'
import { isHour, isDay, isTime, ...etc } from 'match-iz/dates/utc'
```

| [Time](https://github.com/shuckster/match-iz/wiki/Date-Pattern-helpers#time) | [Days of the week](https://github.com/shuckster/match-iz/wiki/Date-Pattern-helpers#days-of-the-week) | [Weeks of the month](https://github.com/shuckster/match-iz/wiki/Date-Pattern-helpers#weeks-of-the-month) | [Months](https://github.com/shuckster/match-iz/wiki/Date-Pattern-helpers#months) | [Years](https://github.com/shuckster/match-iz/wiki/Date-Pattern-helpers#years) |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `isHour(0..23)`                                                              | `isDay(-31..31)`                                                                                     | `nthSun(-5..5)`                                                                                          | `isMonth(1..12)`                                                                 | `isYear(n)`                                                                    |
| `isMinute(0..59)`                                                            | `isDayOfWeek(0..6)`                                                                                  | `nthMon(-5..5)`                                                                                          | -                                                                                | `isWeekNumber(1..52)`                                                          |
| `isSecond(0..59)`                                                            | -                                                                                                    | `nthTue(-5..5)`                                                                                          | `isJan`                                                                          | `isLeapYear`                                                                   |
| -                                                                            | `isSun`                                                                                              | `nthWed(-5..5)`                                                                                          | `isFeb`                                                                          | -                                                                              |
| `isAM`                                                                       | `isMon`                                                                                              | `nthThu(-5..5)`                                                                                          | `isMar`                                                                          | -                                                                              |
| `isPM`                                                                       | `isTue`                                                                                              | `nthFri(-5..5)`                                                                                          | `isApr`                                                                          | -                                                                              |
| `isMorning`                                                                  | `isWed`                                                                                              | `nthSat(-5..5)`                                                                                          | `isMay`                                                                          | -                                                                              |
| `isAfternoon`                                                                | `isThu`                                                                                              | -                                                                                                        | `isJun`                                                                          | -                                                                              |
| `isEvening`                                                                  | `isFri`                                                                                              | -                                                                                                        | `isJul`                                                                          | -                                                                              |
| -                                                                            | `isSat`                                                                                              | -                                                                                                        | `isAug`                                                                          | -                                                                              |
| `isBefore(date)`                                                             | -                                                                                                    | -                                                                                                        | `isSep`                                                                          | -                                                                              |
| `isAfter(date)`                                                              | -                                                                                                    | -                                                                                                        | `isOct`                                                                          | -                                                                              |
| -                                                                            | -                                                                                                    | -                                                                                                        | `isNov`                                                                          | -                                                                              |
| `inThePast(n,timeFrame)`                                                     | -                                                                                                    | -                                                                                                        | `isDec`                                                                          | -                                                                              |
| `inTheNext(n,timeFrame)`                                                     | -                                                                                                    | -                                                                                                        | -                                                                                | -                                                                              |
| `inTheFuture(n,timeFrame)`                                                   | -                                                                                                    | -                                                                                                        | -                                                                                | -                                                                              |
| -                                                                            | -                                                                                                    | -                                                                                                        | -                                                                                | -                                                                              |
| `isTime(ms)`                                                                 | -                                                                                                    | -                                                                                                        | -                                                                                | -                                                                              |
| -                          | -                                     | -                                         | -                 | -                     |
| `inDay/s(Date)`               | -                                     | -                                         | -                 | -                     |
| `inMonth/s(Date)`               | -                                     | -                                         | -                 | -                     |
| `inYear/s(Date)`               | -                                     | -                                         | -                 | -                     |

## Installation / Imports

```
$ pnpm i match-iz
```

```js
// ESM
import { match, when, otherwise, ...core lib } from 'match-iz'
import { isAM, isPM, ...date pattern-helpers } from 'match-iz/dates'
import { isTime, ...UTC date pattern-helpers } from 'match-iz/dates/utc'

// CJS
const { match, when, otherwise, ...core lib } = require('match-iz')
const { isAM, isPM, ...date pattern-helpers } = require('match-iz/dates')
const { isTime, ...UTC date pattern-helpers } = require('match-iz/dates/utc')
```

Browser/UMD:

```html
<script src="https://unpkg.com/match-iz/dist/match-iz.browser.js"></script>
<script>
  const { match, when, otherwise, ...core lib } = matchiz
  const { isAM, isPM, ...date pattern-helpers } = matchiz
  const { isTime, ...UTC date pattern-helpers } = matchiz.utc
</script>
```
