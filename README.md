# Dreaming Zodiac Open Data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25531335.svg)](https://doi.org/10.5281/zenodo.25531335)

Eleven small, documented data sets about birthdays, zodiac signs, the Moon, dreams and the next two total solar eclipses. They come from studies published on [Dreaming Zodiac](https://www.dreamingzodiac.com/data), and every file is plain CSV (UTF-8, comma separated, one header row).

Several of them test popular beliefs, and some of the answers are "no": Nobel laureates are spread over the zodiac signs as chance would have it, and the full moon barely changes the number of births. Astrology and numerology are cultural traditions; nothing here is evidence that they predict anything.

| Question | Short answer | Files |
|---|---|---|
| [Which zodiac sign and which birthday are the most common?](#zodiac-births) | Leo is the most common Sun sign (8.97 % of 85,712,738 births) and Capricorn the rarest (7.61 %). | [CSV](data/us-births-by-zodiac-sign-1994-2014.csv), [CSV](data/us-births-by-birthday-1994-2014.csv) |
| [Are more babies born on a full moon?](#moon-phase-births) | Barely: the calendar day of the full moon had 0.74 % more births than expected (±0.32 points), far smaller than the weekday or holiday effects. | [CSV](data/us-births-by-moon-phase-1994-2014.csv) |
| [What is the rarest Life Path number?](#life-path-births) | Life Path 33 is the rarest: 0.29 % of births with the reduce-each-part method. | [CSV](data/life-path-numbers-us-births-1994-2014.csv) |
| [What do people dream about most – judging by what they search?](#dream-search-index) | Teeth falling out leads (7.8 % of matched points), ahead of snakes and death and the dead. | [CSV](data/dream-search-index-2026.csv) |
| [How common is each defined, undefined and open Human Design center?](#human-design-centers) | The average chart has 4.81 defined centers. | [CSV](data/human-design-centers-20000-charts.csv) |
| [Is the healing-crystal boom over – and where did the interest go?](#crystal-search-trends) | All ten crystal searches we tracked fell in the US between 2022 and 2026 ('healing crystals' -59 %, 'clear quartz meaning' -73 %), while precious-gem searches rose ('sapphire meaning' +81 %, 'diamond meaning' +48 %) and 'cat spiritual meaning' rose 52 %. | [CSV](data/crystal-and-spiritual-sign-searches-2022-2026.csv) |
| [What can a birth chart show without a birth time?](#no-birth-time) | The Moon changes sign on 43.9 % of days, so without a time it is often uncertain; on 48.9 % of days no Sun, Moon or planet changes sign at all. | [CSV](data/sign-change-on-birth-day-1950-2025.csv) |
| [How many people live in the path of totality, and in which countries and cities?](#eclipse-2027) | About 38.6 million people in 395 towns of 15,000+ live inside the path – most in Algeria and Saudi Arabia; Jeddah is the largest city in totality and Algiers misses it at 99.9 %. | [CSV](data/total-solar-eclipse-2027-population.csv) |
| [How many people in Australia and New Zealand live inside the path of totality, and how long does it last in each place?](#eclipse-2028) | About 8.1 million people in 75 towns of 15,000+ live inside the path – 70 % of them in Sydney (3 min 48 s of totality); Newcastle misses it at 99.7 %. | [CSV](data/total-solar-eclipse-2028-australia-new-zealand.csv) |
| [Is any zodiac sign over-represented among Nobel laureates?](#nobel-signs) | No – the spread fits chance (p = 0.156). | [CSV](data/nobel-laureates-by-sun-sign.csv), [CSV](data/nobel-laureates-birth-dates.csv) |
| [Are some zodiac signs and birthdays over-represented in the US Congress?](#congress-signs) | One birthday stands out: 70 members were born on February 22, George Washington's birthday, about twice the 33 expected. | [CSV](data/us-congress-members-by-sun-sign.csv), [CSV](data/us-congress-members-by-birthday.csv) |

<a id="zodiac-births"></a>

## US births by zodiac sign and birthday, 1994–2014

**Which zodiac sign and which birthday are the most common?** Leo is the most common Sun sign (8.97 % of 85,712,738 births) and Capricorn the rarest (7.61 %). September 9 is the most common birthday; December 25 the rarest.

**Method.** Every day's births were assigned the Sun sign it really had that year (from our own ephemeris, not fixed calendar dates), then summed by sign and averaged by calendar date.

**Source.** [CDC/NCHS and Social Security Administration daily US births 1994–2014, as published by FiveThirtyEight (CC BY 4.0)](https://github.com/fivethirtyeight/data/tree/master/births).

- [`us-births-by-zodiac-sign-1994-2014.csv`](data/us-births-by-zodiac-sign-1994-2014.csv) (12 rows): `births_1994_2014` total births; `share_pct` share of all births; `days_per_year` average days the Sun spends in the sign; `births_per_day`; `index_vs_even_spread` births per day against the all-year average (100 = average)
- [`us-births-by-birthday-1994-2014.csv`](data/us-births-by-birthday-1994-2014.csv) (366 rows): `avg_births_per_day` average births on that calendar date; `rank_of_366` (1 = most common); `sun_sign_in_most_years`

Full study: [dreamingzodiac.com/articles/most-common-zodiac-signs-birth-data](https://www.dreamingzodiac.com/articles/most-common-zodiac-signs-birth-data)

<a id="moon-phase-births"></a>

## US births by Moon phase, 1994–2014

**Are more babies born on a full moon?** Barely: the calendar day of the full moon had 0.74 % more births than expected (±0.32 points), far smaller than the weekday or holiday effects.

**Method.** Each day's births were divided by the average of the same weekday in the same month and year, holidays excluded (7,329 days left), and grouped by the Moon's exact phase from our ephemeris.

**Source.** [CDC/NCHS and Social Security Administration daily US births 1994–2014, as published by FiveThirtyEight (CC BY 4.0)](https://github.com/fivethirtyeight/data/tree/master/births).

- [`us-births-by-moon-phase-1994-2014.csv`](data/us-births-by-moon-phase-1994-2014.csv) (10 rows): `births_vs_expected_pct` difference from the expected number of births; `days` days in the group

Full study: [dreamingzodiac.com/articles/full-moon-births-data](https://www.dreamingzodiac.com/articles/full-moon-births-data)

<a id="life-path-births"></a>

## Life Path numbers of US births, 1994–2014

**What is the rarest Life Path number?** Life Path 33 is the rarest: 0.29 % of births with the reduce-each-part method. How common the master numbers are depends heavily on the method.

**Method.** The Life Path of every birth date was calculated twice – reducing month, day and year separately (our calculator) and adding all digits – and weighted by the real number of births that day.

**Source.** [CDC/NCHS and Social Security Administration daily US births 1994–2014, as published by FiveThirtyEight (CC BY 4.0)](https://github.com/fivethirtyeight/data/tree/master/births).

- [`life-path-numbers-us-births-1994-2014.csv`](data/life-path-numbers-us-births-1994-2014.csv) (12 rows): `pct_births_reduce_each_part`, `pct_births_add_all_digits` share of births with each calculation method; `pct_calendar_days_1940_2025` share of all dates, for comparison

Full study: [dreamingzodiac.com/articles/rarest-life-path-number](https://www.dreamingzodiac.com/articles/rarest-life-path-number)

<a id="dream-search-index"></a>

## Dream Search Index 2026

**What do people dream about most – judging by what they search?** Teeth falling out leads (7.8 % of matched points), ahead of snakes and death and the dead.

**Method.** Google and Bing autocomplete for five dream phrases plus a–z (US English), each suggestion weighted 10 (first) to 1 (tenth): 6,931 points, 84 % matched to 152 dream symbols.

**Source.** Google and Bing autocomplete, US English.

- [`dream-search-index-2026.csv`](data/dream-search-index-2026.csv) (20 rows): `share_of_matched_points_pct`; `example_suggestion` a real autocomplete phrase; `page` path of our page about the symbol

Full study: [dreamingzodiac.com/articles/most-common-dreams](https://www.dreamingzodiac.com/articles/most-common-dreams)

<a id="human-design-centers"></a>

## Human Design centers in 20,000 charts

**How common is each defined, undefined and open Human Design center?** The average chart has 4.81 defined centers. The Head center is the one most often completely open (35.6 %).

**Method.** 20,000 seeded random birth moments 1950–2010 (seed 20261127), each charted with our own Human Design code; a center is open when none of its gates is activated.

**Source.** Our own calculation.

- [`human-design-centers-20000-charts.csv`](data/human-design-centers-20000-charts.csv) (9 rows): share of charts in which each center is `defined`, `undefined` or completely `open`

Full study: [dreamingzodiac.com/articles/human-design-centers](https://www.dreamingzodiac.com/articles/human-design-centers)

<a id="crystal-search-trends"></a>

## Crystal and spiritual-sign searches, 2022–2026

**Is the healing-crystal boom over – and where did the interest go?** All ten crystal searches we tracked fell in the US between 2022 and 2026 ('healing crystals' -59 %, 'clear quartz meaning' -73 %), while precious-gem searches rose ('sapphire meaning' +81 %, 'diamond meaning' +48 %) and 'cat spiritual meaning' rose 52 %.

**Method.** Weekly US Google Trends interest (262 weeks to 2026-12-13) for 36 terms (crystals, birthstones and animal signs) in comparisons of five, each anchored by 'owl spiritual meaning'; each term averaged over five consecutive 52-week windows; change = last window / first window − 1. Values are on the scale of their own comparison.

**Source.** [Google Trends](https://trends.google.com/), US.

- [`crystal-and-spiritual-sign-searches-2022-2026.csv`](data/crystal-and-spiritual-sign-searches-2022-2026.csv) (36 rows): `comparison` topic group; `window_2022` … `window_2026` 52-week averages; `change_2022_2026_pct`. Terms were measured in several comparisons with different scales, so follow one term over time rather than comparing the levels of two terms

Full study: [dreamingzodiac.com/articles/healing-crystals](https://www.dreamingzodiac.com/articles/healing-crystals)

<a id="no-birth-time"></a>

## Zodiac sign changes on the day of birth, 1950–2025

**What can a birth chart show without a birth time?** The Moon changes sign on 43.9 % of days, so without a time it is often uncertain; on 48.9 % of days no Sun, Moon or planet changes sign at all.

**Method.** Every UTC calendar day from 1950 to 2025 (27,759 days) was checked with our ephemeris for a sign change of the Sun, Moon, Mercury, Venus, Mars, Jupiter and Saturn.

**Source.** Our own ephemeris.

- [`sign-change-on-birth-day-1950-2025.csv`](data/sign-change-on-birth-day-1950-2025.csv) (7 rows): `pct_of_days_sign_changes` share of days on which the body changes zodiac sign

Full study: [dreamingzodiac.com/articles/birth-chart-without-birth-time](https://www.dreamingzodiac.com/articles/birth-chart-without-birth-time)

<a id="eclipse-2027"></a>

## Who will see the total solar eclipse of August 2, 2027

**How many people live in the path of totality, and in which countries and cities?** About 38.6 million people in 395 towns of 15,000+ live inside the path – most in Algeria and Saudi Arabia; Jeddah is the largest city in totality and Algiers misses it at 99.9 %.

**Method.** All 34,215 GeoNames towns of 15,000+ people were run through local eclipse circumstances computed from NASA's Besselian elements; populations are GeoNames figures.

**Source.** NASA Besselian elements (F. Espenak); populations from [GeoNames](https://www.geonames.org/) (CC BY 4.0).

- [`total-solar-eclipse-2027-population.csv`](data/total-solar-eclipse-2027-population.csv) (35 rows): `level` country, city or near miss; `people` living in totality; `totality_seconds`; `sun_altitude_deg`; `pct_sun_covered`

Full study: [dreamingzodiac.com/articles/solar-eclipse-2027-who-will-see-it](https://www.dreamingzodiac.com/articles/solar-eclipse-2027-who-will-see-it)

<a id="eclipse-2028"></a>

## Who will see the total solar eclipse of July 22, 2028

**How many people in Australia and New Zealand live inside the path of totality, and how long does it last in each place?** About 8.1 million people in 75 towns of 15,000+ live inside the path – 70 % of them in Sydney (3 min 48 s of totality); Newcastle misses it at 99.7 %.

**Method.** All 34,215 GeoNames towns of 15,000+ people were run through local eclipse circumstances computed from NASA's Besselian elements (F. Espenak); populations are GeoNames figures.

**Source.** NASA Besselian elements (F. Espenak); populations from [GeoNames](https://www.geonames.org/) (CC BY 4.0).

- [`total-solar-eclipse-2028-australia-new-zealand.csv`](data/total-solar-eclipse-2028-australia-new-zealand.csv) (30 rows): `level` place or country; coordinates, local contact times, `totality_seconds`, `pct_sun_covered`, `people_in_totality`

Full study: [dreamingzodiac.com/articles/total-solar-eclipse-july-2028-australia](https://www.dreamingzodiac.com/articles/total-solar-eclipse-july-2028-australia)

<a id="nobel-signs"></a>

## Nobel Prize laureates by Sun sign, 1901–2026

**Is any zodiac sign over-represented among Nobel laureates?** No. Of 979 laureates with a full birth date, Gemini has the most (100 vs ~84 expected) and Capricorn the fewest (62 vs ~79), but a chi-square test gives p = 0.156; no single prize differs from chance either.

**Method.** Birth dates from the Nobel Prize API (CC0); Sun sign from our ephemeris at 12:00 UTC on the birth date; expected counts from the share of days the Sun spends in each sign, 1850–2000.

**Source.** [Nobel Prize API](https://www.nobelprize.org/about/developer-zone-2/) (CC0).

- [`nobel-laureates-by-sun-sign.csv`](data/nobel-laureates-by-sun-sign.csv) (96 rows): `group` all laureates or one prize; `laureates` observed; `expected` from the days the Sun spends in the sign; `group_chi_square`, `group_p_value` test for the whole group
- [`nobel-laureates-birth-dates.csv`](data/nobel-laureates-birth-dates.csv) (979 rows): `nobel_id` id in the Nobel Prize API; `born`; `categories`; `prize_years`

Full study: [dreamingzodiac.com/articles/smartest-zodiac-sign](https://www.dreamingzodiac.com/articles/smartest-zodiac-sign)

<a id="congress-signs"></a>

## Members of the US Congress by Sun sign and birthday, 1789–2026

**Are some zodiac signs and birthdays over-represented in the US Congress?** February 22, George Washington's birthday, is the most common birthday: 70 of 12,052 members with a full birth date, against about 33 expected. The surplus appears in all five birth periods tested. Among all members Pisces leads, but for members born since 1900 the signs fit chance (p = 0.731).

**Method.** Birth dates of 12,771 members, 12,052 of them complete and from 1753 on (earlier dates may follow the Julian calendar); Sun sign from our ephemeris; expected counts from the share of days the Sun spends in each sign. We tested many dates and groups, so treat small differences with caution.

**Source.** [congress-legislators, the @unitedstates project](https://github.com/unitedstates/congress-legislators) (CC0).

- [`us-congress-members-by-sun-sign.csv`](data/us-congress-members-by-sun-sign.csv): `group` set of members; `members` observed; `expected` from `share_of_days`; `group_size`; `group_chi_square`, `group_p_value` test for the whole group
- [`us-congress-members-by-birthday.csv`](data/us-congress-members-by-birthday.csv): `month_day` (MM-DD); `members` born on that date

Full study: [dreamingzodiac.com/articles/zodiac-sign-of-most-politicians](https://www.dreamingzodiac.com/articles/zodiac-sign-of-most-politicians)

## Use in Python

```python
import pandas as pd

births = pd.read_csv("data/us-births-by-zodiac-sign-1994-2014.csv")
print(births.sort_values("births_per_day", ascending=False)[["sign", "births_per_day"]])
```

## Licence and citation

The data sets are free to use, also commercially, under [CC BY 4.0](LICENSE). Please credit Dreaming Zodiac with a link to https://www.dreamingzodiac.com/data, and keep the credit of the original source named in each section.

> Dreaming Zodiac (2026). Dreaming Zodiac Open Data [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25531335

Found a mistake? Please open an issue.
