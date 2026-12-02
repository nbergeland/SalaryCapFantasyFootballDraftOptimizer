# Data build report

- Built: 2026-12-02T06:56:18+00:00
- Season: 2026
- Players in bundle: **668**
- News lines: 25

## Source status

| Source | Status |
|---|---|
| sleeper_players | ok |
| sleeper_projections | ok |
| ffc_adp | ok |
| espn_kona | ok |
| espn_byes | ok |
| boone | ok (278 ranks, 0 values, 104d old - STALE, re-run the boone-refresh workflow) |
| fantasypros | skipped (no key) |

## Counts

- Sleeper players DB entries: 4392
- Sleeper projection rows: 3307
- Dropped (no stats, no ADP): 2229
- ESPN matched / added: 650 / 1
- FFC matched / added: 193 / 0
- Backfilled from the Sleeper players DB: 40 (0 team corrections)
- Players marked OUT: 130
- Carrying a superflex (2QB) ADP: 347 (of which QB: 46)
- FantasyPros headlines parsed: 0
- Pool before cutoff: 998 → kept 668

### Position breakdown

- QB: 63
- RB: 162
- WR: 235
- TE: 106
- K: 70
- DST: 32

## Auction values

- Replacement points: {'DST': 91.9, 'QB': 291.5, 'WR': 169.9, 'RB': 164.7, 'TE': 156.0, 'K': 116.6}
- $/VORP scale: 0.4157 (calibration factor 0.9494)
- ESPN-priced players: 97
- Sleeper-priced players: 0 (auction keys seen in the feed: none)
- Mean abs error of the VORP model vs ESPN prices: 6.36

## Marked OUT (excluded from recommendations) (130)

- A.J. Brown (NE WR): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Adam Randall (BAL RB): sleeper injury_status=Out
- Alec Pierce (IND WR): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Arian Smith (NYJ WR): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Ben Skowronek (PIT WR): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Ben VanSumeren (KC RB): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Bhayshul Tuten (JAX RB): sleeper injury_status=Out
- Blake Grupe (LAR K): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Brashard Smith (KC RB): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Brenen Thompson (LAC WR): sleeper injury_status=Out
- Brenton Strange (JAX TE): sleeper injury_status=Out
- Brevin Jordan (HOU TE): sleeper injury_status=Out
- Brian Robinson Jr. (ATL RB): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- British Brooks (HOU RB): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Brock Bowers (LV TE): sleeper injury_status=Out, espn injuryStatus=OUT
- Brock Purdy (SF QB): sleeper injury_status=Out
- CJ Donaldson (NO RB): sleeper injury_status=Out
- Carson Beck (ARI QB): sleeper injury_status=Out
- Carson Wentz (MIN QB): sleeper injury_status=Out
- Case Keenum (CHI QB): sleeper injury_status=Out
- Christian Kirk (SF WR): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Christian Watson (GB WR): sleeper injury_status=Out
- Cole Kmet (CHI TE): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Colston Loveland (CHI TE): sleeper injury_status=Out, espn injuryStatus=OUT
- Dalevon Campbell (LAC WR): espn injuryStatus=INJURY_RESERVE
- Dallas Goedert (PHI TE): sleeper injury_status=Out
- Davante Adams (LAR WR): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Davis Allen (LAR TE): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- De'Von Achane (MIA RB): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- De'Zhaun Stribling (SF WR): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Dean Connors (LAR RB): sleeper injury_status=IR
- Demond Claiborne (MIN RB): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Denzel Boston (CLE WR): sleeper injury_status=Out
- Derius Davis (LAC WR): sleeper injury_status=Out
- Deshaun Watson (CLE QB): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Dillon Gabriel (CLE QB): sleeper injury_status=Out
- Dont'e Thornton Jr. (LV WR): sleeper injury_status=Out
- Dontayvion Wicks (PHI WR): sleeper injury_status=IR, espn injuryStatus=INJURY_RESERVE
- Drake Maye (NE QB): sleeper injury_status=Out, espn injuryStatus=OUT
- Drew Allar (PIT QB): sleeper injury_status=Out
- …and 90 more

## Teamless season-enders dropped (retired-player DB residue) (4)

- Adam Vinatieri (K)
- Alex Tanney (QB)
- Nick Keizer (TE)
- Stephen Hauschka (K)

## D/ST opening-month schedule (softest slate first) (32)

- 49ers D/ST: avg opponent offense rank 26.2 (vs LAR, MIA, ARI, DEN) — season proj 81
- Chiefs D/ST: avg opponent offense rank 25.2 (vs DEN, IND, MIA, LV) — season proj 91
- Seahawks D/ST: avg opponent offense rank 23.5 (vs NE, ARI, WAS, LAC) — season proj 110
- Giants D/ST: avg opponent offense rank 21.5 (vs DAL, LAR, TEN, ARI) — season proj 93
- Titans D/ST: avg opponent offense rank 21.2 (vs NYJ, PHI, NYG, BAL) — season proj 71
- Raiders D/ST: avg opponent offense rank 20.5 (vs MIA, LAC, NO, KC) — season proj 62
- Jaguars D/ST: avg opponent offense rank 20.2 (vs CLE, DEN, NE, CIN) — season proj 90
- Ravens D/ST: avg opponent offense rank 20.2 (vs IND, NO, DAL, TEN) — season proj 106
- Eagles D/ST: avg opponent offense rank 20.0 (vs WAS, TEN, CHI, LAR) — season proj 98
- Falcons D/ST: avg opponent offense rank 19.5 (vs PIT, CAR, GB, NO) — season proj 78
- Rams D/ST: avg opponent offense rank 18.2 (vs SF, NYG, DEN, PHI) — season proj 99
- Commanders D/ST: avg opponent offense rank 18.0 (vs PHI, DAL, SEA, IND) — season proj 71
- Vikings D/ST: avg opponent offense rank 17.8 (vs GB, CHI, TB, MIA) — season proj 104
- Chargers D/ST: avg opponent offense rank 17.5 (vs ARI, LV, BUF, SEA) — season proj 81
- Steelers D/ST: avg opponent offense rank 17.2 (vs ATL, NE, CIN, CLE) — season proj 106
- Cowboys D/ST: avg opponent offense rank 16.0 (vs NYG, WAS, BAL, HOU) — season proj 76
- Buccaneers D/ST: avg opponent offense rank 15.8 (vs CIN, CLE, MIN, GB) — season proj 91
- Bears D/ST: avg opponent offense rank 15.8 (vs CAR, MIN, PHI, NYJ) — season proj 87
- Cardinals D/ST: avg opponent offense rank 15.2 (vs LAC, SEA, SF, NYG) — season proj 79
- Jets D/ST: avg opponent offense rank 14.8 (vs TEN, GB, DET, CHI) — season proj 78
- Lions D/ST: avg opponent offense rank 14.2 (vs NO, BUF, NYJ, CAR) — season proj 104
- Broncos D/ST: avg opponent offense rank 14.2 (vs KC, JAX, LAR, SF) — season proj 110
- Bills D/ST: avg opponent offense rank 13.8 (vs HOU, DET, LAC, NE) — season proj 90
- Colts D/ST: avg opponent offense rank 12.8 (vs BAL, KC, HOU, WAS) — season proj 95
- Dolphins D/ST: avg opponent offense rank 12.5 (vs LV, SF, KC, MIN) — season proj 69
- Saints D/ST: avg opponent offense rank 12.0 (vs DET, BAL, LV, ATL) — season proj 71
- Browns D/ST: avg opponent offense rank 12.0 (vs JAX, TB, CAR, PIT) — season proj 72
- Panthers D/ST: avg opponent offense rank 11.5 (vs CHI, ATL, CLE, DET) — season proj 69
- Patriots D/ST: avg opponent offense rank 11.2 (vs SEA, PIT, JAX, BUF) — season proj 96
- Texans D/ST: avg opponent offense rank 11.0 (vs BUF, CIN, IND, DAL) — season proj 114
- Bengals D/ST: avg opponent offense rank 10.5 (vs TB, HOU, PIT, JAX) — season proj 72
- Packers D/ST: avg opponent offense rank 7.8 (vs MIN, NYJ, ATL, TB) — season proj 92


- Boone matched: 259 ranks, 0 salary-cap values
## Boone rows with no pool match (19)

- Days of Fantasy (rank 29)
- E. All Jr. (rank 265)
- E. Wilson (rank 273)
- J. Ferguson (rank 178)
- J. Johnson (rank 159)
- J. Williams (rank 43)
- J. Williams (rank 50)
- J. Wright (rank 223)
- K. Allen (rank 162)
- K. Allen (rank 198)
- K. Coleman (rank 266)
- M. Davis (rank 282)
- M. Washington (rank 157)
- M. Washington Jr. (rank 153)
- N. Whittington (rank 297)
- R. Davis (rank 167)
- R. White (rank 114)
- T. Etienne (rank 279)
- T. Ferguson (rank 171)

## Injury disagreements (Sleeper vs ESPN) (51)

- Adam Randall (RB): sleeper=Out/Active espn=ACTIVE
- Bhayshul Tuten (RB): sleeper=Out/Active espn=QUESTIONABLE
- Brenen Thompson (WR): sleeper=Out/Active espn=QUESTIONABLE
- Brenton Strange (TE): sleeper=Out/Active espn=QUESTIONABLE
- Brevin Jordan (TE): sleeper=Out/Active espn=QUESTIONABLE
- Brock Purdy (QB): sleeper=Out/Active espn=QUESTIONABLE
- Carson Beck (QB): sleeper=Out/Active espn=QUESTIONABLE
- Carson Wentz (QB): sleeper=Out/Active espn=ACTIVE
- Case Keenum (QB): sleeper=Out/Active espn=ACTIVE
- Christian Watson (WR): sleeper=Out/Active espn=QUESTIONABLE
- Dalevon Campbell (WR): sleeper=Questionable/Inactive espn=INJURY_RESERVE
- Dallas Goedert (TE): sleeper=Out/Active espn=QUESTIONABLE
- Denzel Boston (WR): sleeper=Out/Active espn=QUESTIONABLE
- Derius Davis (WR): sleeper=Out/Active espn=QUESTIONABLE
- Dillon Gabriel (QB): sleeper=Out/Active espn=ACTIVE
- Dont'e Thornton Jr. (WR): sleeper=Out/Active espn=ACTIVE
- Drew Allar (QB): sleeper=Out/Active espn=ACTIVE
- Elijah Sarratt (WR): sleeper=Out/Active espn=ACTIVE
- Emanuel Wilson (RB): sleeper=Out/Active espn=ACTIVE
- Grant Calcaterra (TE): sleeper=Out/Active espn=ACTIVE
- Isaac Guerendo (RB): sleeper=PUP/Active espn=OUT
- J.K. Dobbins (RB): sleeper=Sus/Active espn=ACTIVE
- Jahan Dotson (WR): sleeper=Out/Active espn=QUESTIONABLE
- Jake Ferguson (TE): sleeper=Out/Active espn=QUESTIONABLE
- Jalen Milroe (QB): sleeper=Out/Active espn=ACTIVE
- Jalen Royals (WR): sleeper=Out/Active espn=QUESTIONABLE
- Jelani Woods (TE): sleeper=Out/Active espn=ACTIVE
- Joe Royer (TE): sleeper=PUP/Active espn=OUT
- Jordan Addison (WR): sleeper=Out/Active espn=QUESTIONABLE
- Jordan Watkins (WR): sleeper=Out/Active espn=QUESTIONABLE
- Josh Jacobs (RB): sleeper=Out/Active espn=QUESTIONABLE
- Justin Herbert (QB): sleeper=Out/Active espn=QUESTIONABLE
- Justin Joly (TE): sleeper=Out/Active espn=ACTIVE
- Juwan Johnson (TE): sleeper=Out/Active espn=QUESTIONABLE
- Kaden Wetjen (WR): sleeper=Out/Active espn=ACTIVE
- Kayshon Boutte (WR): sleeper=Out/Active espn=QUESTIONABLE
- Keaton Mitchell (RB): sleeper=Out/Active espn=QUESTIONABLE
- Kenneth Walker III (RB): sleeper=Out/Active espn=ACTIVE
- Lil'Jordan Humphrey (WR): sleeper=Out/Active espn=ACTIVE
- Luke McCaffrey (WR): sleeper=Out/Active espn=QUESTIONABLE
- …and 11 more

## Team disagreements (1)

- Dameon Pierce (RB): sleeper=CHI espn=PHI ffc=—

## Projection splits (194)

- Steelers D/ST (DST): sleeper=88.0 espn=132.7
- Jets D/ST (DST): sleeper=64.0 espn=99.8
- Broncos D/ST (DST): sleeper=96.0 espn=130.1
- Cardinals D/ST (DST): sleeper=66.0 espn=97.7
- Kendre Miller (RB): sleeper=5.6 espn=80.6
- Zach Charbonnet (RB): sleeper=67.2 espn=137.0
- Keaton Mitchell (RB): sleeper=96.9 espn=27.5
- DeMario Douglas (WR): sleeper=80.4 espn=141.7
- Marvin Mims Jr. (WR): sleeper=69.9 espn=149.1
- Parker Washington (WR): sleeper=212.4 espn=44.4
- Dontayvion Wicks (WR): sleeper=70.4 espn=20.5
- Darnell Washington (TE): sleeper=85.1 espn=13.5
- Anthony Richardson Sr. (QB): sleeper=21.3 espn=70.4
- Tank Bigsby (RB): sleeper=65.2 espn=109.7
- KaVontae Turpin (WR): sleeper=71.5 espn=104.2
- Cameron Dicker (K): sleeper=100.0 espn=143.9
- Jaylen Warren (RB): sleeper=170.6 espn=250.2
- Isiah Pacheco (RB): sleeper=53.6 espn=213.8
- Jalen Nailor (WR): sleeper=130.6 espn=23.9
- Christian Watson (WR): sleeper=207.6 espn=50.0
- Malik Willis (QB): sleeper=270.1 espn=2.4
- Kyren Williams (RB): sleeper=208.0 espn=284.0
- John Metchie III (WR): sleeper=48.8 espn=1.2
- Alec Pierce (WR): sleeper=177.9 espn=70.9
- Zamir White (RB): sleeper=5.1 espn=64.7
- Isaiah Likely (TE): sleeper=157.3 espn=99.4
- Dameon Pierce (RB): sleeper=4.3 espn=51.5
- Jahan Dotson (WR): sleeper=71.2 espn=32.8
- Jalen Tolbert (WR): sleeper=34.2 espn=71.5
- Riley Patterson (K): sleeper=65.0 espn=29.9
- Joshua Palmer (WR): sleeper=32.6 espn=111.2
- Chuba Hubbard (RB): sleeper=147.9 espn=258.5
- Justin Fields (QB): sleeper=34.7 espn=299.3
- Dyami Brown (WR): sleeper=4.9 espn=107.3
- Tutu Atwell (WR): sleeper=10.7 espn=114.3
- Najee Harris (RB): sleeper=26.3 espn=95.0
- Nick Westbrook-Ikhine (WR): sleeper=29.5 espn=109.5
- Darnell Mooney (WR): sleeper=73.4 espn=160.8
- Jauan Jennings (WR): sleeper=105.7 espn=192.7
- Rico Dowdle (RB): sleeper=161.1 espn=84.0
- …and 154 more

## ESPN rows not matched and not added (349)

- Malik Davis (DAL RB) rank=329
- Kene Nwangwu (NYJ RB) rank=408
- Bam Knight (ARI RB) rank=433
- Eli Heidenreich (PIT RB) rank=445
- Erick All Jr. (CIN TE) rank=449
- Jalon Daniels (TB QB) rank=481
- Sam Howell (DAL QB) rank=487
- Kyle Juszczyk (SF RB) rank=1002
- Hollywood Brown ( WR) rank=1047
- Hunter Luepke (DAL RB) rank=1096
- Laquon Treadwell (IND WR) rank=1153
- Alec Ingold (LAC RB) rank=1162
- Tay Martin (DET WR) rank=1182
- Adam Prentice (DEN RB) rank=1203
- Michael Burton (CLE RB) rank=1208
- Kenny Pickett (CAR QB) rank=1233
- Andrew Beck (NYJ RB) rank=1252
- Jonathan Mingo (DAL WR) rank=1253
- Hunter Long (ARI TE) rank=1255
- Johnny Mundt (PHI TE) rank=1259
- Carsen Ryan (CLE TE) rank=1261
- Kyle McCord (MIA QB) rank=1266
- Drew Lock (SEA QB) rank=1268
- Patrick Ricard (NYG RB) rank=1273
- Corey Kiner (NE RB) rank=1294
- Braxton Berrios (NYG WR) rank=1318
- Ke'Shawn Williams (ARI WR) rank=1322
- Myles Price (MIN WR) rank=1323
- Cooper Rush ( QB) rank=1328
- Gunner Olszewski (NYG WR) rank=1341
- AJ Dillon ( RB) rank=1343
- Trey Sermon (ATL RB) rank=1345
- Elijah Moore (PHI WR) rank=1346
- Zach Wilson (NO QB) rank=1347
- Simi Fehoko (ARI WR) rank=1352
- Sam Ehlinger (DEN QB) rank=1353
- D.J. Montgomery (IND WR) rank=1355
- Calvin Austin III (NYG WR) rank=1359
- Cole Turner (MIA TE) rank=1361
- Ty Chandler (NO RB) rank=1362
- …and 309 more

## FFC rows with no Sleeper match (0)

_none_

---

ADP data courtesy of Fantasy Football Calculator (fantasyfootballcalculator.com).
