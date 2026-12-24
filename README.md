# Dreaming Zodiac Open Data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25531335.svg)](https://doi.org/10.5281/zenodo.25531335)

Twenty-three documented data sets about birthdays, zodiac signs, the Moon, planet retrogrades, the seasons, planet positions, Lunar New Year, dreams and the next two total solar eclipses. They come from studies published on [Dreaming Zodiac](https://www.dreamingzodiac.com/data), and every file is plain CSV (UTF-8, comma separated, one header row).

Several of them test popular beliefs, and some of the answers are "no": Nobel laureates are spread over the zodiac signs as chance would have it, and the full moon barely changes the number of births. Astrology and numerology are cultural traditions; nothing here is evidence that they predict anything.

| Question | Short answer | Files |
|---|---|---|
| [Which zodiac sign and which birthday are the most common?](#zodiac-births) | Leo is the most common Sun sign (8.97 % of 85,712,738 births) and Capricorn the rarest (7.61 %). | [CSV](data/us-births-by-zodiac-sign-1994-2014.csv), [CSV](data/us-births-by-birthday-1994-2014.csv) |
| [Are more babies born on a full moon?](#moon-phase-births) | Barely: the calendar day of the full moon had 0.74 % more births than expected (±0.32 points), far smaller than the weekday or holiday effects. | [CSV](data/us-births-by-moon-phase-1994-2014.csv) |
| [What is the rarest Life Path number?](#life-path-births) | Life Path 33 is the rarest: 0.29 % of births with the reduce-each-part method. | [CSV](data/life-path-numbers-us-births-1994-2014.csv) |
| [What do people dream about most – judging by what they search?](#dream-search-index) | Teeth falling out leads (7.8 % of matched points), ahead of snakes and death and the dead. | [CSV](data/dream-search-index-2026.csv) |
| [How common is each defined, undefined and open Human Design center?](#human-design-centers) | The average chart has 4.80 defined centers. | [CSV](data/human-design-centers-20000-charts.csv) |
| [Is the healing-crystal boom over – and where did the interest go?](#crystal-search-trends) | All ten crystal searches we tracked fell in the US between 2022 and 2026 ('healing crystals' -59 %, 'clear quartz meaning' -73 %), while precious-gem searches rose ('sapphire meaning' +81 %, 'diamond meaning' +48 %) and 'cat spiritual meaning' rose 52 %. | [CSV](data/crystal-and-spiritual-sign-searches-2022-2026.csv) |
| [What can a birth chart show without a birth time?](#no-birth-time) | The Moon changes sign on 43.9 % of days, so without a time it is often uncertain; on 48.9 % of days no Sun, Moon or planet changes sign at all. | [CSV](data/sign-change-on-birth-day-1950-2025.csv) |
| [How many people live in the path of totality, and in which countries and cities?](#eclipse-2027) | About 38.6 million people in 395 towns of 15,000+ live inside the path – most in Algeria and Saudi Arabia; Jeddah is the largest city in totality and Algiers misses it at 99.9 %. | [CSV](data/total-solar-eclipse-2027-population.csv) |
| [How many people in Australia and New Zealand live inside the path of totality, and how long does it last in each place?](#eclipse-2028) | About 8.1 million people in 75 towns of 15,000+ live inside the path – 70 % of them in Sydney (3 min 48 s of totality); Newcastle misses it at 99.7 %. | [CSV](data/total-solar-eclipse-2028-australia-new-zealand.csv) |
| [Is any zodiac sign over-represented among Nobel laureates?](#nobel-signs) | No – the spread fits chance (p = 0.156). | [CSV](data/nobel-laureates-by-sun-sign.csv), [CSV](data/nobel-laureates-birth-dates.csv) |
| [Are some zodiac signs and birthdays over-represented in the US Congress?](#congress-signs) | One birthday stands out: 70 members were born on February 22, George Washington's birthday, about twice the 33 expected. | [CSV](data/us-congress-members-by-sun-sign.csv), [CSV](data/us-congress-members-by-birthday.csv) |
| [How often and for how long is Mercury retrograde?](#mercury-retrogrades) | Mercury turns retrograde 633 times in 201 years and spends 19.1 % of the time moving backwards. | [CSV](data/mercury-retrogrades-1900-2100.csv) |
| [When is each planet retrograde from 2025 to 2030?](#planet-retrogrades) | 57 retrogrades fall in these six years: Mercury has 19, Venus four and Mars only three. | [CSV](data/planet-retrogrades-2025-2030.csv) |
| [When do the seasons begin each year?](#equinoxes-solstices) | The December solstice is on December 21 in eight of eleven years and on December 22 in 2027, 2031 and 2035 (UTC). | [CSV](data/equinoxes-solstices-2025-2035.csv) |
| [Which tarot birth card is the rarest?](#birth-date-arcana) | The Devil (15), on 8 of 21,915 birth dates; The Magician never appears. | [CSV](data/tarot-birth-cards-1950-2009.csv), [CSV](data/destiny-matrix-centres-1950-2009.csv) |
| [How much do the zodiac sign dates move from year to year?](#zodiac-sign-dates) | Each of the 12 boundaries wanders across about two and a half days between 1900 and 2100. For births from 1950 to 2025 a standard list of fixed dates gives the wrong Sun sign for 1.3 % of birth moments (UTC), about one in 79. | [CSV](data/zodiac-sign-dates-1900-2100.csv) |
| [Are fewer babies born in the Year of the Goat?](#goat-year-births) | In China, yes: the birth rate was below the surrounding years in all five Goat years from 1967 to 2015, by 4.8 % on average, the lowest of the twelve animals. | [CSV](data/birth-rate-by-chinese-zodiac-year-1962-2022.csv) |
| [Is Lunar New Year on the same day in China, Korea and Vietnam?](#lunar-new-year-dates) | Usually. From 1976 to 2050 the dates differ in only seven years: 1985, 1988, 1997, 2007, 2027, 2028 and 2030. In 2027 China and Vietnam celebrate on February 6 and South Korea on February 7, because the new moon falls at 23:56 in Beijing and 00:56 in Seoul. | [CSV](data/lunar-new-year-china-korea-vietnam-1976-2100.csv) |
| [Which rising sign is the rarest?](#rising-sign-frequency) | In the northern hemisphere Aries and Pisces: 5.0 % each at 40° north, against 10.6 % for Leo and for Scorpio. | [CSV](data/rising-sign-frequency-by-latitude.csv) |
| [How often is the Moon void of course, and for how long?](#void-of-course-moon) | 15.7 % of the time: 32,244 periods in 201 years, half of them shorter than 6.3 hours. | [CSV](data/void-of-course-moon-1900-2100.csv), [by year](data/void-of-course-moon-by-year-1900-2100.csv) |
| [Is the most common zodiac sign the same in every country?](#europe-births) | No: Cancer and Leo are practically level in Europe, Leo leads in the US, and Aries led in Sweden and Norway in 1960–1979. | [CSV](data/europe-births-by-zodiac-sign.csv) |
| [Which name number is the most common?](#name-numbers) | 3, with 14.04 % of 348 million Americans; 2 is the rarest. | [CSV](data/first-name-numbers-us-1880-2017.csv) |
| [Where are the planets on a given day?](#ephemeris) | Daily positions of the Sun, Moon, planets and mean lunar node for 1930–2030. | [2025](data/ephemeris-2025.csv), [2026](data/ephemeris-2026.csv), [2027](data/ephemeris-2027.csv), [2028](data/ephemeris-2028.csv), [2029](data/ephemeris-2029.csv), [2030](data/ephemeris-2030.csv), [1930–2024](data/ephemeris-archive) |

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

**How common is each defined, undefined and open Human Design center?** The average chart has 4.80 defined centers. The Head center is the one most often completely open (35.6 %).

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
- [`total-solar-eclipse-2027-towns.csv`](data/total-solar-eclipse-2027-towns.csv) (395 rows): every town in totality with coordinates, time zone, population, local start and end times, `totality_seconds` and `sun_altitude_deg`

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

<a id="mercury-retrogrades"></a>

## Every Mercury retrograde, 1900–2100

**How often and for how long is Mercury retrograde?** Mercury turns retrograde 633 times in 201 years and spends 19.1 % of the time moving backwards. A retrograde lasts 22.2 days on average, from 19.8 (1912) to 24.2 days (2072). 171 years have three starts, 30 have four; the next year with four is 2029.

**Method.** Daily apparent geocentric longitudes of Mercury (ecliptic of date) from NASA JPL Horizons; each station is the turning point of a curve fitted through seven daily positions. Times in UT.

**Source.** [NASA JPL Horizons](https://ssd.jpl.nasa.gov/horizons/).

- [`mercury-retrogrades-1900-2100.csv`](data/mercury-retrogrades-1900-2100.csv) (633 rows): `station_retrograde_utc`, `station_direct_utc` start and end; `degree`, `sign` and `degree_direct`, `sign_direct` Mercury's position at each; `days` length

More: [dreamingzodiac.com/articles/mercury-retrograde-dates-survival-guide](https://www.dreamingzodiac.com/articles/mercury-retrograde-dates-survival-guide)

<a id="planet-retrogrades"></a>

## Retrograde dates of all eight planets, 2025–2030

**When is each planet retrograde from 2025 to 2030?** 57 retrogrades fall in these six years, and 54 of them begin in them. Mercury has 19 of 19 to 24 days, Venus four and Mars only three. Pluto's are the longest at 163 to 164 days.

**Method.** Stations from our own ephemeris, given as UTC dates. On December 24, 2026 all 114 turning dates were compared with daily longitudes from [NASA JPL Horizons](https://ssd.jpl.nasa.gov/horizons/) and every one agreed.

- [`planet-retrogrades-2025-2030.csv`](data/planet-retrogrades-2025-2030.csv) (57 rows): `planet`, `station_retrograde_utc`, `station_direct_utc`, `days`

More: [dreamingzodiac.com/ephemeris](https://www.dreamingzodiac.com/ephemeris#retrogrades)

<a id="equinoxes-solstices"></a>

## Equinoxes and solstices, 2025–2035

**On what day and at what time do the seasons begin each year?** The December solstice falls on December 21 in eight of the eleven years and on December 22 in 2027, 2031 and 2035 (UTC). The March equinox is on March 20 in every one of them.

**Method.** The moment the Sun reaches 0°, 90°, 180° and 270° of ecliptic longitude, solved from our own ephemeris to the minute. All 44 times are within one minute of [NASA JPL Horizons](https://ssd.jpl.nasa.gov/horizons/).

- [`equinoxes-solstices-2025-2035.csv`](data/equinoxes-solstices-2025-2035.csv) (44 rows): `year`, `event`, `time_utc`

More: [dreamingzodiac.com/articles/solstices-equinoxes-2027](https://www.dreamingzodiac.com/articles/solstices-equinoxes-2027#by-year)

<a id="birth-date-arcana"></a>

## Tarot birth cards and Destiny Matrix centres, birth dates 1950–2009

**Which tarot birth card is the rarest?** The Devil (15) is the rarest Personality card, on 8 of 21,915 birth dates, and The Magician never appears. In the Destiny Matrix six of the 22 numbers never stand in the centre.

**Method.** Each calendar day from January 1, 1950 to December 31, 2009 was counted once. These are shares of dates, not of people.

- [`tarot-birth-cards-1950-2009.csv`](data/tarot-birth-cards-1950-2009.csv) (22 rows): `number`, `card`, `birth_dates`, `percent`
- [`destiny-matrix-centres-1950-2009.csv`](data/destiny-matrix-centres-1950-2009.csv) (22 rows): `number`, `birth_dates`, `percent`

More: [dreamingzodiac.com/tarot/birth-card](https://www.dreamingzodiac.com/tarot/birth-card#rarity)

<a id="zodiac-sign-dates"></a>

## Exact zodiac sign dates, 1900–2100

**How much do the zodiac sign dates move from year to year?** Each of the 12 boundaries wanders across about two and a half days between 1900 and 2100. For births from 1950 to 2025 a standard list of fixed dates gives the wrong Sun sign for 1.3 % of birth moments (UTC), about one in 79.

**Method.** Daily apparent geocentric longitudes of the Sun (ecliptic of date) from NASA JPL Horizons; the moment the Sun reaches each multiple of 30° was solved from a curve through seven daily positions. Times in UT.

**Source.** [NASA JPL Horizons](https://ssd.jpl.nasa.gov/horizons/).

- [`zodiac-sign-dates-1900-2100.csv`](data/zodiac-sign-dates-1900-2100.csv) (201 rows): one row per year; `sun_enters_…_utc` moment the Sun enters each sign

More: [dreamingzodiac.com/articles/zodiac-season-dates-2027](https://www.dreamingzodiac.com/articles/zodiac-season-dates-2027)

<a id="goat-year-births"></a>

## Birth rates by Chinese zodiac year, 1962–2022

**Are fewer babies born in the Year of the Goat?** In China, yes: the birth rate was below the surrounding years in all five Goat years from 1967 to 2015, by 4.8 % on average, the lowest of the twelve animals. South Korea, Vietnam and Japan show no such dip. In the Dragon year 2012 it was 12 % above in China and 20 % in Hong Kong.

**Method.** Crude birth rate of each calendar year divided by the mean of the two years before and the two years after. Calendar years stand in for lunar years, which start in late January or February. Policy changes (for example China's in 1979 and 2016) are not removed.

**Source.** [World Bank, World Development Indicators, SP.DYN.CBRT.IN (CC BY 4.0)](https://data.worldbank.org/indicator/SP.DYN.CBRT.IN).

- [`birth-rate-by-chinese-zodiac-year-1962-2022.csv`](data/birth-rate-by-chinese-zodiac-year-1962-2022.csv) (610 rows): `chinese_zodiac_year` animal; `births_per_1000` crude birth rate; `difference_from_neighbouring_years_percent`

More: [dreamingzodiac.com/articles/chinese-new-year-2027-year-of-the-fire-goat](https://www.dreamingzodiac.com/articles/chinese-new-year-2027-year-of-the-fire-goat)

<a id="lunar-new-year-dates"></a>

## Lunar New Year dates in China, South Korea and Vietnam, 1976–2100

**Is Lunar New Year on the same day in China, Korea and Vietnam?** Usually. From 1976 to 2050 the dates differ in only seven years: 1985, 1988, 1997, 2007, 2027, 2028 and 2030. In 2027 China and Vietnam celebrate on February 6 and South Korea on February 7, because the new moon falls at 23:56 in Beijing and 00:56 in Seoul.

**Method.** New moons, the December solstice and leap months calculated in UTC+8, UTC+9 and UTC+7 (Meeus). China's dates agree with the published tables for 1920–2032. Future dates assume today's time zones and calendar rules.

**Source.** Our own calculation.

- [`lunar-new-year-china-korea-vietnam-1976-2100.csv`](data/lunar-new-year-china-korea-vietnam-1976-2100.csv) (125 rows): `china`, `south_korea`, `vietnam` date in each country; `new_moon_utc`; `same_day` yes or no

More: [dreamingzodiac.com/articles/chinese-new-year-2027-year-of-the-fire-goat](https://www.dreamingzodiac.com/articles/chinese-new-year-2027-year-of-the-fire-goat)

<a id="rising-sign-frequency"></a>

## Rising sign frequency by latitude

**Which rising sign is the rarest?** In the northern hemisphere Aries and Pisces: 5.0 % each at 40° north, against 10.6 % for Leo and for Scorpio. At 60° north Aries and Pisces fall to 2.0 %; on the equator every sign has 7.7–8.9 %. In the southern hemisphere Virgo and Libra are the rarest.

**Method.** Oblique ascension of each 30° sign (obliquity 23.436°) as a share of one turn of the Earth, assuming births spread evenly over the day.

**Source.** Our own calculation.

- [`rising-sign-frequency-by-latitude.csv`](data/rising-sign-frequency-by-latitude.csv) (25 rows): `latitude` in degrees, south negative; one column per rising sign, percent of births

More: [dreamingzodiac.com/zodiac/rising-sign-calculator](https://www.dreamingzodiac.com/zodiac/rising-sign-calculator)

<a id="void-of-course-moon"></a>

## Every void-of-course Moon, 1900–2100

**How often is the Moon void of course, and for how long?** The Moon is void of course 15.7 % of the time: 32,244 periods in 201 years, half of them shorter than 6.3 hours. The yearly share runs from 6.2 % (1911) to 26.4 % (2013); the longest single period was 57.3 hours in June 2001.

**Method.** From the Moon's last exact conjunction, sextile, square, trine or opposition to the Sun or a planet (Mercury to Pluto) until it enters the next sign. Checked against NASA JPL Horizons daily positions for 1930–2024: 99.9 % of periods match within 10 minutes. The rest are cases where the last aspect falls within about three minutes of the sign change.

**Source.** Our own calculation.

- [`void-of-course-moon-1900-2100.csv`](data/void-of-course-moon-1900-2100.csv) (32,244 rows): `void_start_utc`, `void_end_utc`; `hours` length; `moon_sign`, `next_sign`; `last_aspect` and `to` the aspect and body that open the period (empty when the Moon makes no aspect in the sign)
- [`void-of-course-moon-by-year-1900-2100.csv`](data/void-of-course-moon-by-year-1900-2100.csv) (201 rows): `void_periods`, `void_hours`, `pct_of_year`, `longest_hours`, `periods_over_24h`; a period counts in the year it ends

More: [dreamingzodiac.com/lunar/void-of-course-moon](https://www.dreamingzodiac.com/lunar/void-of-course-moon)

<a id="europe-births"></a>

## Births by zodiac sign in 37 European and neighbouring countries

**Is the most common zodiac sign the same in every country?** No. Cancer (9.08 %) and Leo (9.05 %) are practically level overall and Sagittarius is the rarest (7.64 %). In Sweden and Norway Aries led in 1960–1979.

**Method.** Eurostat's births by month (`demo_fmonth`) were split between the two signs of each month by the hours the Sun spent in each that year. On US daily data the method is within 0.05 points, except Scorpio (−0.10) and Capricorn (+0.18). Source: Eurostat, reuse authorised with acknowledgement.

- [`europe-births-by-zodiac-sign.csv`](data/europe-births-by-zodiac-sign.csv): `country`, `period`, `births` in the period, `sign`, `share_pct`; the last ten reported years, and the years before 1980 where there are at least ten

More: [dreamingzodiac.com/articles/most-common-zodiac-signs-birth-data](https://www.dreamingzodiac.com/articles/most-common-zodiac-signs-birth-data#europe)

<a id="name-numbers"></a>

## Numerology numbers of US first names, 1880–2017

**Which name number is the most common?** 3 (14.04 % of 348 million people); 2 is the rarest (4.61 %). The master numbers 11, 22 and 33 together cover 19 %.

**Method.** Every first name in the Social Security data (R package [babynames](https://github.com/hadley/babynames), CC0) was given its Pythagorean numbers, keeping 11, 22 and 33, and weighted by the number of people. Names given to fewer than five children in a year are not in the source.

- [`first-name-numbers-us-1880-2017.csv`](data/first-name-numbers-us-1880-2017.csv): `number`, `name_number_pct`, `women_pct`, `men_pct`, `soul_urge_pct`, `personality_pct`, `most_common_names`

More: [dreamingzodiac.com/numerology/name-calculator](https://www.dreamingzodiac.com/numerology/name-calculator#how-common)

<a id="ephemeris"></a>

## Daily ephemeris, 1930–2030

**Where are the planets on a given day?** Geocentric ecliptic longitude (0–360°, tropical zodiac) of the Sun, Moon, Mercury to Pluto and the mean lunar node, every day at 00:00 UTC.

**Method.** Calculated with our own ephemeris and compared with NASA JPL Horizons.

- [`ephemeris-2025.csv`](data/ephemeris-2025.csv), [`ephemeris-2026.csv`](data/ephemeris-2026.csv), [`ephemeris-2027.csv`](data/ephemeris-2027.csv), [`ephemeris-2028.csv`](data/ephemeris-2028.csv), [`ephemeris-2029.csv`](data/ephemeris-2029.csv), [`ephemeris-2030.csv`](data/ephemeris-2030.csv): `date_utc_00h`; longitude of each body in degrees; `…_retro` is `R` when the planet is retrograde

- [`data/ephemeris-archive`](data/ephemeris-archive): one file per year, 1930–2024, taken from NASA JPL Horizons, same columns

More: [dreamingzodiac.com/ephemeris](https://www.dreamingzodiac.com/ephemeris)

## Use in Python

```python
import pandas as pd

births = pd.read_csv("data/us-births-by-zodiac-sign-1994-2014.csv")
print(births.sort_values("births_per_day", ascending=False)[["sign", "births_per_day"]])
```

## Licence and citation

The data sets are free to use, also commercially, under [CC BY 4.0](LICENSE). Please credit Dreaming Zodiac with a link to https://www.dreamingzodiac.com/data, and keep the credit of the original source named in each section.

> Dreaming Zodiac (2026). Dreaming Zodiac Open Data [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25531335

## Changes

- **1.5.0 (2026-12-24):** retrogrades of all eight planets 2025–2030, equinoxes and solstices 2025–2035, tarot birth cards and Destiny Matrix centres of all birth dates 1950–2009.
- **1.4.0 (2026-12-23):** births by zodiac sign in 37 European and neighbouring countries; numerology numbers of US first names.
- **1.3.0 (2026-12-23):** void-of-course Moon 1900–2100, all 395 towns in the 2027 path of totality, daily ephemeris 1930–2024.
- **1.2.0 (2026-12-23):** six new data sets (Mercury retrogrades, zodiac sign dates, birth rates by Chinese zodiac year, Lunar New Year dates, rising sign frequency, daily ephemeris). The Human Design centers were recalculated with a more accurate ephemeris; shares changed by at most 0.2 points.
- **1.1.0 (2026-12-22):** members of the US Congress by Sun sign and birthday.

Found a mistake? Please open an issue.
