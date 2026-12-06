# Datsun 240Z Auction Dataset: Data Card

This card covers the two data files used in the project.

| File | Used in | Rows | Columns | Sale dates |
|---|---|---|---|---|
| `bat_240z_sold_2022_2026.csv` | Round 1 notebook | 289 | 80 | 2022-01-08 to 2026-11-24 |
| `bat_240z_sold_2015_2026.csv` | Round 2 notebook | 591 | 83 | 2015-03-18 to 2026-11-24 |

The 289 round 1 cars are all in the round 2 file. The data files are kept private because they were collected from Bring a Trailer listings.

## Source and collection

- Source: completed Datsun 240Z auctions on Bring a Trailer (model page `bringatrailer.com/datsun/240z/`).
- Collected on 2026-12-05 with an AI browser assistant. On that day the model page listed 813 completed auctions, 602 of them sold.
- Scope: every sold auction of a car. No sampling. Excluded: auctions where the reserve was not met, and 11 parts listings (carburetors, wheels).
- Each listing page was read once in a normal browser. Only factual fields were recorded. Seller names and bidder names were not saved.
- The description text is not stored. Round 1 stores keyword counts only. Round 2 also stores a bag of words (`desc_bag`): the words of the description sorted alphabetically, so word counts are kept but the sentences cannot be read.
- Fields that only exist after an auction ends (number of bids, comments, views) were not collected, to avoid data leakage.

## Checks

- Sold price was recorded twice (results list and listing page) and matched for all 591 rows. The sale date from the results list is within one day of the auction end time on the listing page for all rows.
- The 289 cars of round 1 were read again for round 2 with a different method. Of the 72 shared columns, 60 are identical in every row, including price, date, mileage, engine type, transmission, color, wheels and photo count. The other 12 differ for known reasons (see Known limits).

## Sales per year (round 2 file)

| Year | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Cars | 11 | 16 | 34 | 58 | 54 | 60 | 69 | 59 | 56 | 54 | 48 | 72 |
| Median price (USD) | 15,750 | 17,000 | 18,000 | 17,875 | 22,625 | 24,495 | 32,240 | 29,250 | 27,750 | 26,625 | 29,500 | 24,000 |

## Columns (round 2 file)

### Identity and target

| column | meaning |
|---|---|
| id | row number, sorted by sale date |
| url | listing URL |
| title | listing title |
| sale_date, sale_year | auction end date and its year |
| sold_price_usd | **target**: winning bid in USD |

### Auction and seller

| column | meaning |
|---|---|
| no_reserve | 1 if the auction had no reserve |
| premium_listing | 1 if tagged Premium |
| bat_alumni | 1 if the car was sold on the site before |
| country | USA or CAN |
| city, state, zip | seller location (see Known limits for older listings) |
| location_missing | 1 if no location could be read |
| dealer | 1 = dealer, 0 = private party |
| seller_type_missing | 1 if the seller type is not listed |
| lot | lot number |
| chassis | chassis number as listed |
| chassis_n | how many rows share this chassis |
| resale_in_data | 1 if the same chassis has an earlier sale in the file |

### Vehicle

| column | meaning |
|---|---|
| model_year | model year from the title |
| series1 | 1 if the title says Series I |
| fairlady | 1 if the title says Fairlady |
| mileage_shown, mileage_km, mileage_miles | odometer number as listed, whether it is in kilometers, and the value in miles |
| tmu | 1 if the listing says true mileage unknown |
| mileage_missing | 1 if no mileage was listed |
| engine_type | L24 (stock 2.4L), L26, L28, stroker (2.9 to 3.3L), V8, other, unknown |
| engine_disp_l | engine displacement in liters |
| engine_swap | 1 if the engine is known and is not an L24 |
| engine_missing | 1 if no engine is listed |
| trans_speeds, automatic | number of gears, and 1 if automatic |
| color | basic color from the paint line of the listing details |
| repaint_listed | 1 if the paint line says repainted or refinished |
| wheel_size_in | wheel diameter in inches |
| wheels_stock | 1 if the wheels line mentions steel wheels, hubcaps or covers |
| n_detail_items | number of bullet items in the listing details |

### Keyword counts (`kw_`, 25 columns)

Each `kw_` column counts how many times a group of keywords appears in the title, the listing details and the description. `kw_rust`, `kw_corrosion` and `kw_flaws` use the description only. These are automatic counts, not hand-checked labels.

rust, rust_repair, corrosion, refurb, repaint, color_change, rebuilt, alt_engine, turbo, carbs, efi, headers, suspension, brakes, body_mods, roll_bar, race, award, stored, dash_crack, reupholstered, records, docs, project, flaws

### Sentence counts (`cond_`, round 2 only)

Each `cond_` column counts sentences of the description that match a pattern.

| column | sentences counted |
|---|---|
| cond_rust_noted | mentions rust or corrosion, without words such as repair, replaced or rust-free |
| cond_not_running | says the car is not running, does not start, or is inoperable |
| cond_needs_work | says the car needs or will require work, or is incomplete or disassembled |
| cond_accident | mentions an accident or collision |

### Flags, listing size and text

| column | meaning |
|---|---|
| sunroof, ac, lsd, rhd | 1 if sunroof / air conditioning / limited-slip differential / right-hand drive is mentioned |
| vintage_z_program | 1 if the Nissan Vintage Z restoration program is mentioned |
| clean_title, title_issue | 1 if a clean title / a salvage, bonded or branded title or a bill of sale is mentioned |
| numbers_matching | 1 if numbers-matching is mentioned |
| long_term_owner | 1 if the title says one-owner, original-owner or family-owned |
| years_owned | number from titles like "46-Years-Owned" |
| modified_in_title | 1 if the title says Modified |
| desc_words, desc_paras | word count and paragraph count of the description |
| n_photos | number of gallery photos |
| desc_bag | description words in alphabetical order (bag of words) |

## Known limits

- **Older listings have fewer details.** Listings from 2015 to 2021 use an older page layout. For these 302 cars, color is missing for 66%, wheel size for 59%, and the engine is not listed for 23 cars.
- **Location is incomplete for older listings.** The older layout stores the location differently. It was read in a second pass that was interrupted, so 83 cars sold from 2015 to 2020 have no location (`location_missing` = 1), and 88 more have a state but no city or zip.
- **Description words come from paragraphs only.** In round 2 the bag of words and the keyword counts use the paragraphs of the description. Bullet lists inside a description are not included. Round 1 included them, which is why `desc_words` is lower in round 2 for 68 of the 289 shared cars and a few keyword counts differ.
- **Videos.** `n_videos` is in the round 1 file only. The round 2 method could not count videos reliably, so the column was dropped.
- **Mileage** is the number shown on a 5-digit odometer, so it can be much lower than the true mileage. 318 of 591 listings say the true mileage is unknown and 42 list no mileage.
- **Keyword and sentence counts are rough.** A count says how often a pattern appears, not what the sentence means.
- **Repeat sales.** 35 cars were sold more than once (44 resale rows). Use `chassis` so that the same car is not on both sides of a split.
- **Unusual sales.** Two rows are not normal 240Z market sales and are removed in both notebooks: a Fairlady Z432 at $250,000 (a different model) and BaT Lot #100,000 at $124,240 (a charity auction). A 21k-mile 1971 car that sold for $310,000 in 2020 is kept.
- **Photo count** was read after the auction ended. Sellers sometimes add photos during an auction, so it is only close to what a buyer sees.
- **Round 1 file only:** three keyword columns (`kw_rustfree`, `kw_orig_paint`, `kw_unmodified`) are zero in every row and are not used.
