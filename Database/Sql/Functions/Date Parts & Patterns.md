#db #sql

[[#EXTRACT Parts (Postgres)]]
[[#DATEPART/DATEDIFF/DATEADD Parts (SQL Server)]]
[[#TO_CHAR Patterns (Postgres)]]
[[#FORMAT Patterns (SQL Server)]]

### EXTRACT Parts (Postgres)

| Part              | Undocumented aliases          | Unit |
| ----------------- | ----------------------------- | ---- |
| `CENTURY`         | `c`, `cent`, `centuries`      | +    |
| `DAY`             | `d`, `days`                   | +    |
| `DECADE`          | `dec`, `decs`, `decades`      | +    |
| `HOUR`            | `h`, `hr`, `hrs`, `hours`     | +    |
| `MINUTE`          | `m`, `min`, `mins`, `minutes` | +    |
| `SECOND`          | `s`, `sec`, `secs`, `seconds` | +    |
| `MILLISECONDS`    | `ms`, `msec`, `msecs`         | +    |
| `MICROSECONDS`    | `us`, `usec`, `usecs`         | +    |
| `MILLENNIUM`      | `mil`, `mils`, `millennia`    | +    |
| `MONTH`           | `mon`, `mons`, `months`       | +    |
| `QUARTER`         | `qtr`                         | +    |
| `WEEK`            | `w`, `weeks`                  | +    |
| `YEAR`            | `y`, `yr`, `yrs`, `years`     | +    |
| `TIMEZONE_HOUR`   | `timezone_h`                  |      |
| `TIMEZONE_MINUTE` | `timezone_m`                  |      |
| `DOW`             |                               |      |
| `DOY`             |                               |      |
| `EPOCH`           |                               |      |
| `ISODOW`          |                               |      |
| `ISOYEAR`         |                               |      |
| `JULIAN`          |                               |      |
| `TIMEZONE`        |                               |      |


### DATEPART/DATEDIFF/DATEADD Parts (SQL Server)

| Part          | Abbreviations    | Trunc part |
| ------------- | ---------------- | ---------- |
| `YEAR`        | `yy`, `yyyy`     | +          |
| `QUARTER`     | `qq`, `q`        | +          |
| `MONTH`       | `mm`, `m`        | +          |
| `DAYOFYEAR`   | `dy`, `y`        | +          |
| `DAY`         | `dd`, `d`        | +          |
| `WEEK`        | `wk`, `ww`       | +          |
| `ISO_WEEK`    | `isowk`, `isoww` | +          |
| `WEEKDAY`     | `dw`, `w`        |            |
| `HOUR`        | `hh`             | +          |
| `MINUTE`      | `mi`, `n`        | +          |
| `SECOND`      | `ss`, `s`        | +          |
| `MILLISECOND` | `ms`             | +          |
| `MICROSECOND` | `mcs`            | +          |
| `NANOSECOND`  | `ns`             |            |
| `TZOFFSET`    | `tz`             |            |


### TO_CHAR Patterns (Postgres)

Combine specifiers w/ separators `/`, `,`,  `-`,  ` `, `:`, etc

Parts related (case matter):
- Year: `YYYY`, `YYY`, `YY`, `Y`, `Y,YYY`, `IYYY`, `IYY`, `IY`, `I`, `CC`, `BC`, `bc`, `AD`, `ad`, `B.C.`, `b.c.`, `A.D.`, `a.d.`
- Quarter / month: `Q`, `MM`, `MONTH`, `Month`, `month`, `MON`, `Mon`, `mon`, `RM`, `rm`
- Week / day: `WW`, `IW`, `W`, `DDD`, `IDDD`, `DD`, `D`, `ID`, `DAY`, `Day`, `day`, `DY`, `Dy`, `dy`, `J`
- Time: `HH`, `HH12`, `HH24`, `MI`, `SS`, `MS`, `US`, `FF1`-`FF6` (PG 18+), `SSSS`, `SSSSS`, `AM`, `am`, `PM`, `pm`, `A.M.`, `a.m.`, `P.M.`, `p.m.`
- Time zone: `TZ`, `tz`, `TZH`, `TZM`, `OF`

Modifiers: 
- `FM` (prefix, strip padding), 
- `TH`/`th` (suffix, ordinal), 
- `FX` (prefix, fixed format), 
- `TM` (prefix, translation mode)

### FORMAT Patterns (SQL Server)

Combine specifiers w/ separators `-`, `/`, `:`, ` `, `,`, etc.
Single letter = preset (culture dependent) standard formats

Custom parts (case sensitive):
- Year: `y`, `yy`, `yyy`, `yyyy`, `yyyyy`, `g`/`gg` (era)
- Month: `M`, `MM`, `MMM`, `MMMM`
- Day: `d`, `dd`, `ddd`, `dddd`
- Time: `h`, `hh`, `H`, `HH`, `m`, `mm`, `s`, `ss`, `f`-`fffffff`, `F`-`FFFFFFF`, `t`, `tt`
- Time zone: `z`, `zz`, `zzz`, `K`
- Separators: `:` (time sep), `/` (date sep) → culture replace them
- Literals: `'text'`, `"text"`, `\c` (escape one char)

Standard formats (single letter, `'%d'` to get real char):
- Date: `d` (short), `D` (long), `Y`/`y` (year+month), `M`/`m` (month+day)
- Date+time: `f` (long date, short time), `F` (long date, long time), `g` (short date, short time), `G` (short date, long time)
- Time: `t` (short), `T` (long)
- Fixed: `s` (sortable `yyyy-MM-ddTHH:mm:ss`), `u` (universal `yyyy-MM-dd HH:mm:ssZ`), `o`/`O` (round-trip ISO 8601), `R`/`r` (RFC 1123)