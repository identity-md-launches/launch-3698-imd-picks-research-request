# IMD PICKS — markets specialist, 12 events

**Checkpoint** · 2026-12-08 18:27 UTC · Stage 2 of 3 · Tier 3 (2 IMD)  
**Event verdicts** · 12 NO BET. The 18:00 UTC DraftKings snapshot contains both sides of each full-game moneyline and total. Live operator prices, local availability and individual listing terms were **not observed**. EV below is conditional on the quoted snapshot and ordinary full-game settlement.

## Method and source boundaries

- **Prices and availability.** The accessible DraftKings league pages did not expose the requested event grids. The single odds fallback, AgentBets, attributes its timestamped league grids to The Odds API. The reported DraftKings pregame listings pair both sides at the same line and timestamp. Matchups were matched by league, date and team pair. The report uses scheduled UTC starts from Stage 1 and ESPN reference IDs supplied in the brief. The odds feed's estimated starts are seven to ten minutes later. [DraftKings NHL](https://sportsbook.draftkings.com/leagues/hockey/nhl) · [DraftKings NBA](https://sportsbook.draftkings.com/leagues/basketball/nba) · [AgentBets NHL grid](https://agentbets.ai/odds/draftkings/nhl) · [AgentBets NBA grid](https://agentbets.ai/odds/draftkings/nba/)
- **Settlement.** DraftKings includes overtime on ordinary full-game NHL and NBA markets. In an NHL shootout one goal is added to the winner's score and to the game total. Explicit regulation-only markets follow their header. A two-way whole total exactly on the line pushes under the general rules. The two-way winners and half-point totals here have no score-based push on normal completion, although cancellation and interruption rules can still void selections. These published rules establish the general convention. The actual market header and applicable jurisdiction rules remain unconfirmed. [DraftKings hockey rules](https://sportsbook.draftkings.com/es/help/sport-rules/hockey) · [DraftKings basketball rules](https://sportsbook.draftkings.com/help/sport-rules/basketball?intendedSiteExp=US-OH-SA) · [DraftKings Kansas house rules](https://boothillcasino.com/wp-content/uploads/2026/10/KS-DKE-House-Rules-v13.0-EN-CLEAN-9.2.26.pdf#page=8)
- **Forecasts and risk.** Stage 1 supplies form, injuries, winner probabilities and scenario ranges. To translate a hockey candidate total from 5.5 to 6.5, recover each rounded center and endpoint's Poisson mean from P(goals ≥ 6) and compute P(goals ≥ 7). For NBA totals, recover the normal mean for each center and endpoint at the Stage 1 candidate line using σ = 16 points, then evaluate the posted half-point line. The ranges show model and lineup sensitivity and are judgmental. Confidence describes evidence quality independently of p and value. Market risk includes price changes and a different period or line. An NHL under 6.5 can coexist with a Stage 1 over 5.5 lean because exactly six goals clears both. [Stage 1 statistics and source links](specialist-stats.md)
- **Value.** Raw implied probability is 1 ÷ decimal odds, including vig. Conditional EV per unit is p × decimal odds − 1 using full calculation precision before display rounding. For partial settlements use win × (odds − 1) + halfWin × (odds − 1) / 2 − halfLoss / 2 − loss. A push returns the stake. Without verified settlement and the needed probability split, a push or half-settlement market receives no EV or bet. No whole or quarter lines were used.
- **Tier gate.** HIGH PROBABILITY requires p ≥ 65% and EV ≥ +1%. BEST VALUE requires p ≥ 40% and EV ≥ +3%. Apply those thresholds after verifying price, availability, settlement and sufficient evidence. Negative EV, unavailable odds or insufficient evidence yields NO BET. The supplied record of 2 wins, 0 losses and 93 voids or no picks, with mean stated p of 73.2% and observed hit rate of 100%, is calibration context only. Two graded picks offer little calibration evidence.
- **Movement checkpoint.** NHL comparisons use the same reported DraftKings feed at 06:00 and 18:00 UTC. The NBA comparison uses its 04:00 UTC indexed Boston quote and 18:00 UTC grid. The linked pages refresh, so the observed changes are transcribed by event. Movement describes those snapshots. Opening and closing prices and the cause of the moves remain unknown. [NHL snapshots](https://agentbets.ai/odds/draftkings/nhl) · [NBA snapshots](https://agentbets.ai/odds/draftkings/nba/)

Of the named forecasts, San Antonio–Memphis over 218.5 clears the HIGH PROBABILITY thresholds on the snapshot alone. Boston–Atlanta over 217.5, Seattle ML, Edmonton–Minnesota over 5.5, both Winnipeg forecasts and Boston Bruins ML clear the BEST VALUE thresholds on the snapshot alone. The odds still need direct verification. Seattle and the Spurs total stay above break-even at the lower end of their stated scenarios, though both use low-confidence estimates. Memphis ML's +64.8% conditional EV reflects the largest model–price disagreement on the slate, with a 40% model complement against 24.3% raw implied. Its unresolved lineup and the gap between the model and market make that figure a priority for review.

## 1. Vegas Golden Knights at Montreal Canadiens

**Start** · 2026-12-09 00:00 UTC · ESPN 401892881  
**Primary** · **Under 6.5 goals** · p 57% (49%–65%) · LOW  
**Runner-up** · **Vegas Golden Knights ML** · p 51% (43%–59%) · LOW  
**Verdict** · **NO BET** · Live price and listing terms not observed.

| Full-game outcome | American | Decimal | Implied | Snapshot EV |
| --- | ---: | ---: | ---: | ---: |
| Vegas Golden Knights | -112 | 1.893 | 52.8% | -3.5% |
| Montreal Canadiens | -108 | 1.926 | 51.9% | -5.6% |
| Over 6.5 | +114 | 2.140 | 46.7% | -8.0% |
| Under 6.5 | -135 | 1.741 | 57.4% | -0.8% |

**Movement** · ML and total unchanged.

Vegas's adjusted goal difference was +0.25 against Montreal's −0.02, and the scoring model puts six or fewer slightly ahead of seven or more. Both starters were unresolved and the Vegas edge was tiny. [Stage 1 evidence](specialist-stats.md#1-vegas-golden-knights-vs-montreal-canadiens) · [League game listing](https://api-web.nhle.com/v1/gamecenter/2026020486/landing)

## 2. Anaheim Ducks at Ottawa Senators

**Start** · 2026-12-09 00:00 UTC · ESPN 401892882  
**Primary** · **Ottawa Senators ML** · p 59% (51%–66%) · LOW  
**Runner-up** · **Under 6.5 goals** · p 51% (44%–59%) · LOW  
**Verdict** · **NO BET** · Live price and listing terms not observed.

| Full-game outcome | American | Decimal | Implied | Snapshot EV |
| --- | ---: | ---: | ---: | ---: |
| Anaheim Ducks | +160 | 2.600 | 38.5% | +6.6% |
| Ottawa Senators | -192 | 1.521 | 65.8% | -10.3% |
| Over 6.5 | -105 | 1.952 | 51.2% | -3.5% |
| Under 6.5 | -115 | 1.870 | 53.5% | -5.5% |

**Movement** · ML and total unchanged.

Ottawa was 10–3–2 at home, and Anaheim's 117 goals allowed in 31 games put seven or more goals close to even. Both starters and Leo Carlsson's participation remained unresolved. [Stage 1 evidence](specialist-stats.md#2-anaheim-ducks-vs-ottawa-senators) · [League game listing](https://api-web.nhle.com/v1/gamecenter/2026020487/landing)

## 3. Boston Bruins at Florida Panthers

**Start** · 2026-12-09 00:00 UTC · ESPN 401892883  
**Primary** · **Under 6.5 goals** · p 56% (49%–62%) · LOW  
**Runner-up** · **Boston Bruins ML** · p 50% (43%–57%) · LOW  
**Verdict** · **NO BET** · Live price and listing terms not observed.

| Full-game outcome | American | Decimal | Implied | Snapshot EV |
| --- | ---: | ---: | ---: | ---: |
| Boston Bruins | +120 | 2.200 | 45.5% | +10.0% |
| Florida Panthers | -142 | 1.704 | 58.7% | -14.8% |
| Over 6.5 | +114 | 2.140 | 46.7% | -5.7% |
| Under 6.5 | -135 | 1.741 | 57.4% | -2.6% |

**Movement** · ML +130/−155 → +120/−142. Total 5.5 (−130/+110) → 6.5 (+114/−135).

Projected starters Swayman and Markstrom support the under at 6.5, while Boston's stronger adjusted goal difference keeps its road win forecast near even. Both goalies were still projected. [Stage 1 evidence](specialist-stats.md#3-boston-bruins-vs-florida-panthers) · [League game listing](https://api-web.nhle.com/v1/gamecenter/2026020488/landing)

## 4. Chicago Blackhawks at Pittsburgh Penguins

**Start** · 2026-12-09 00:30 UTC · ESPN 401892884  
**Primary** · **Pittsburgh Penguins ML** · p 59% (52%–66%) · LOW  
**Runner-up** · **Under 6.5 goals** · p 54% (47%–61%) · LOW  
**Verdict** · **NO BET** · Live price and listing terms not observed.

| Full-game outcome | American | Decimal | Implied | Snapshot EV |
| --- | ---: | ---: | ---: | ---: |
| Chicago Blackhawks | +180 | 2.800 | 35.7% | +14.8% |
| Pittsburgh Penguins | -218 | 1.459 | 68.6% | -13.9% |
| Over 6.5 | -105 | 1.952 | 51.2% | -9.9% |
| Under 6.5 | -115 | 1.870 | 53.5% | +0.6% |

**Movement** · ML +170/−205 → +180/−218. Total unchanged.

Chicago was 4–10–1 away and was missing Bedard and Kane, supporting Pittsburgh and limiting Chicago's scoring outlook. Both teams allowed over three goals per game and Chicago's goalie was unresolved. [Stage 1 evidence](specialist-stats.md#4-chicago-blackhawks-vs-pittsburgh-penguins) · [League game listing](https://api-web.nhle.com/v1/gamecenter/2026020489/landing)

## 5. New York Rangers at Carolina Hurricanes

**Start** · 2026-12-09 00:00 UTC · ESPN 401892885  
**Primary** · **Carolina Hurricanes ML** · p 72% (65%–77%) · MODERATE  
**Runner-up** · **Under 6.5 goals** · p 57% (51%–64%) · LOW  
**Verdict** · **NO BET** · Live price and listing terms not observed.

| Full-game outcome | American | Decimal | Implied | Snapshot EV |
| --- | ---: | ---: | ---: | ---: |
| New York Rangers | +310 | 4.100 | 24.4% | +14.8% |
| Carolina Hurricanes | -395 | 1.253 | 79.8% | -9.8% |
| Over 6.5 | +105 | 2.050 | 48.8% | -11.8% |
| Under 6.5 | -125 | 1.800 | 55.6% | +2.6% |

**Movement** · ML +250/−310 → +310/−395. Total 6.5, +114/−135 → +105/−125.

Carolina led by about one adjusted goal per game, and the Rangers had a 24-hour turnaround after a 9–2 loss. The total leans lower at 6.5 but is sensitive to the projected goalies and Svechnikov's status. [Stage 1 evidence](specialist-stats.md#5-new-york-rangers-vs-carolina-hurricanes) · [League game listing](https://api-web.nhle.com/v1/gamecenter/2026020490/landing)

## 6. Colorado Avalanche at St. Louis Blues

**Start** · 2026-12-09 01:00 UTC · ESPN 401892886  
**Primary** · **Under 6.5 goals** · p 53% (45%–61%) · LOW  
**Runner-up** · **Colorado Avalanche ML** · p 52% (43%–59%) · LOW  
**Verdict** · **NO BET** · Live price and listing terms not observed.

| Full-game outcome | American | Decimal | Implied | Snapshot EV |
| --- | ---: | ---: | ---: | ---: |
| Colorado Avalanche | -115 | 1.870 | 53.5% | -2.8% |
| St. Louis Blues | -105 | 1.952 | 51.2% | -6.3% |
| Over 6.5 | +100 | 2.000 | 50.0% | -5.5% |
| Under 6.5 | -120 | 1.833 | 54.5% | -3.3% |

**Movement** · ML −110/−110 → −115/−105. Total unchanged.

MacKinnon's absence supports a slight under lean at 6.5, while Colorado's 9–1 recent run and stronger adjusted form support a narrow road edge. Colorado had a 31-hour turnaround and its goalie was unresolved. [Stage 1 evidence](specialist-stats.md#6-colorado-avalanche-vs-st-louis-blues) · [League game listing](https://api-web.nhle.com/v1/gamecenter/2026020491/landing)

## 7. Philadelphia Flyers at Winnipeg Jets

**Start** · 2026-12-09 00:00 UTC · ESPN 401892887  
**Primary** · **Winnipeg Jets ML** · p 60% (52%–68%) · LOW  
**Runner-up** · **Over 5.5 goals** · p 59% (51%–67%) · LOW  
**Verdict** · **NO BET** · Live price and listing terms not observed.

| Full-game outcome | American | Decimal | Implied | Snapshot EV |
| --- | ---: | ---: | ---: | ---: |
| Philadelphia Flyers | +110 | 2.100 | 47.6% | -16.0% |
| Winnipeg Jets | -130 | 1.769 | 56.5% | +6.2% |
| Over 5.5 | -130 | 1.769 | 56.5% | +4.4% |
| Under 5.5 | +110 | 2.100 | 47.6% | -13.9% |

**Movement** · ML +120/−142 → +110/−130. Total unchanged.

Winnipeg's adjusted goal difference was near even against Philadelphia's −0.41, and the paired scoring model favors at least six goals. Both starting goalies and lineups were unconfirmed. [Stage 1 evidence](specialist-stats.md#7-philadelphia-flyers-vs-winnipeg-jets) · [League game listing](https://api-web.nhle.com/v1/gamecenter/2026020492/landing)

## 8. Nashville Predators at Calgary Flames

**Start** · 2026-12-09 01:00 UTC · ESPN 401892888  
**Primary** · **Nashville Predators ML** · p 61% (53%–68%) · LOW  
**Runner-up** · **Over 5.5 goals** · p 58% (50%–66%) · LOW  
**Verdict** · **NO BET** · Live price and listing terms not observed.

| Full-game outcome | American | Decimal | Implied | Snapshot EV |
| --- | ---: | ---: | ---: | ---: |
| Nashville Predators | -148 | 1.676 | 59.7% | +2.2% |
| Calgary Flames | +124 | 2.240 | 44.6% | -12.6% |
| Over 5.5 | -135 | 1.741 | 57.4% | +1.0% |
| Under 5.5 | +114 | 2.140 | 46.7% | -10.1% |

**Movement** · ML −142/+120 → −148/+124. Total 5.5, −130/+110 → −135/+114.

Nashville had a 0.90 adjusted goal-difference advantage, and the paired scoring model favors six or more. Calgary had tried new lines and both starters were unknown. [Stage 1 evidence](specialist-stats.md#8-nashville-predators-vs-calgary-flames) · [League game listing](https://api-web.nhle.com/v1/gamecenter/2026020493/landing)

## 9. Edmonton Oilers at Minnesota Wild

**Start** · 2026-12-09 01:00 UTC · ESPN 401892889  
**Primary** · **Over 5.5 goals** · p 61% (53%–68%) · LOW  
**Runner-up** · **Minnesota Wild ML** · p 57% (49%–65%) · LOW  
**Verdict** · **NO BET** · Live price and listing terms not observed.

| Full-game outcome | American | Decimal | Implied | Snapshot EV |
| --- | ---: | ---: | ---: | ---: |
| Edmonton Oilers | +136 | 2.360 | 42.4% | +1.5% |
| Minnesota Wild | -162 | 1.617 | 61.8% | -7.8% |
| Over 5.5 | -135 | 1.741 | 57.4% | +6.2% |
| Under 5.5 | +114 | 2.140 | 46.7% | -16.5% |

**Movement** · ML and total unchanged.

Both clubs had positive adjusted goal differences, and Minnesota's 7–1–3 home record supports a narrow home lean alongside the over. Edmonton's strong road record, Hyman's absence and uncertain goaltending temper those forecasts. [Stage 1 evidence](specialist-stats.md#9-edmonton-oilers-vs-minnesota-wild) · [League game listing](https://api-web.nhle.com/v1/gamecenter/2026020494/landing)

## 10. Seattle Kraken at San Jose Sharks

**Start** · 2026-12-09 03:00 UTC · ESPN 401892890  
**Primary** · **Seattle Kraken ML** · p 55% (47%–63%) · LOW  
**Runner-up** · **Under 6.5 goals** · p 52% (44%–60%) · LOW  
**Verdict** · **NO BET** · Live price and listing terms not observed.

| Full-game outcome | American | Decimal | Implied | Snapshot EV |
| --- | ---: | ---: | ---: | ---: |
| Seattle Kraken | +120 | 2.200 | 45.5% | +21.0% |
| San Jose Sharks | -142 | 1.704 | 58.7% | -23.3% |
| Over 6.5 | -112 | 1.893 | 52.8% | -8.5% |
| Under 6.5 | -108 | 1.926 | 51.9% | -0.5% |

**Movement** · ML +114/−135 → +120/−142. Total 6.5, −108/−112 → −112/−108.

Seattle's adjusted goal difference was 0.53 better, while its missing forwards temper the total despite San Jose allowing 128 goals in 33 games. The total model is close to even on 6.5 and neither goalie was confirmed. [Stage 1 evidence](specialist-stats.md#10-seattle-kraken-vs-san-jose-sharks) · [League game listing](https://api-web.nhle.com/v1/gamecenter/2026020495/landing)

## 11. Boston Celtics at Atlanta Hawks

**Start** · 2026-12-09 00:00 UTC · ESPN 401937079  
**Primary** · **Over 217.5 points** · p 63% (53%–72%) · LOW  
**Runner-up** · **Boston Celtics ML** · p 57% (50%–64%) · LOW  
**Verdict** · **NO BET** · Live price and listing terms not observed.

| Full-game outcome | American | Decimal | Implied | Snapshot EV |
| --- | ---: | ---: | ---: | ---: |
| Boston Celtics | -197 | 1.508 | 66.3% | -14.1% |
| Atlanta Hawks | +165 | 2.650 | 37.7% | +14.0% |
| Over 217.5 | -115 | 1.870 | 53.5% | +17.2% |
| Under 217.5 | -105 | 1.952 | 51.2% | -27.2% |

**Movement** · ML −205/+171 → −197/+165. Total 216.5 → 217.5, earlier O/U prices not observed.

Boston's +5.7 adjusted net rating against Atlanta's +2.2 supports the road lean, and the Stage 1 scoring model centers near 223 points. Atlanta's five listed absences leave replacement minutes and scoring uncertain. [Stage 1 evidence](specialist-stats.md#11-boston-celtics-vs-atlanta-hawks) · [League game listing](https://www.nba.com/game/0022601229)

## 12. San Antonio Spurs at Memphis Grizzlies

**Start** · 2026-12-09 02:30 UTC · ESPN 401937080  
**Primary** · **Over 218.5 points** · p 65% (55%–72%) · LOW  
**Runner-up** · **San Antonio Spurs ML** · p 60% (49%–67%) · LOW  
**Verdict** · **NO BET** · Live price and listing terms not observed.

| Full-game outcome | American | Decimal | Implied | Snapshot EV |
| --- | ---: | ---: | ---: | ---: |
| San Antonio Spurs | -395 | 1.253 | 79.8% | -24.8% |
| Memphis Grizzlies | +312 | 4.120 | 24.3% | +64.8% |
| Over 218.5 | -105 | 1.952 | 51.2% | +27.6% |
| Under 218.5 | -115 | 1.870 | 53.5% | -35.2% |

**Movement** · Earlier same-book snapshot not observed.

San Antonio's 9–2 road record supports the win forecast, and the Stage 1 scoring model centers near 225 points. Four Memphis availability decisions were unresolved, and the assumed 16-point total deviation is uncalibrated. [Stage 1 evidence](specialist-stats.md#12-san-antonio-spurs-vs-memphis-grizzlies) · [League game listing](https://www.nba.com/game/sas-vs-mem-0022601230)

## Agent

- **Role** · Markets specialist, Stage 2 of 3. One markets review using the existing Stage 1 research. No parallel agent activity is claimed.
- **Open for Stage 3** · Confirm the operator's timestamped two-sided price, exact line, full-game header and jurisdiction availability. Recheck goalies, scratches and NBA active rosters before assessing the conditional EVs and assigning a bet tier. The feed did not provide both sides of spreads in the same grid, so no spread or prop EV was assessed. A comparable earlier Memphis quote was **not observed**.
