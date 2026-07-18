# KKR IPL 2026 — Player Impact Analysis & Auction Strategy
A data-driven analysis of Kolkata Knight Riders' 2026 IPL season using ball-by-ball 
delivery data. Built a match-context-adjusted player impact model to identify each 
player's true contribution to team wins, and used the findings to recommend auction 
strategy for the next season
## Problem Statement

Traditional cricket stats (runs, wickets, economy) don't account for match context — 
a strike rate of 150 means little without knowing whether the pitch favored batting 
that day, and a player's runs matter more or less depending on the pressure of the 
chase when they were scored. This project builds a context-adjusted impact model to 
answer two questions:

1. Which KKR players actually drove wins this season, beyond raw statistics?
2. Where does the squad have gaps that the next auction should address?
## Data Source

- Source: Ball-by-ball delivery data, IPL 2026 season (~17,000 rows across all matches)
- Key columns: match_id, over, innings, striker, bowler, runs_of_bat, extras, 
  wicket_type, batting_team, bowling_team
- Filtered to matches involving KKR for player-level analysis; full match data 
  retained for calculating match-relative performance baselines
  ## Methodology

### Match-relative performance baseline

Rather than comparing players to season-long league averages, every player's 
performance is measured against what was "normal" in that specific match and 
phase (Powerplay/Middle/Death). This ensures a bowler's economy is judged 
against what other bowlers conceded in the same conditions, not a generic 
season number — for example, a 7.06 economy is unremarkable in isolation, 
but excellent if the match average that day was 10+ runs/over.

### Pressure-adjusted batting impact

Beyond runs and strike rate, the model accounts for match situation — required 
run rate and wickets down at the time a batter walked in, plus a bonus for 
batters who anchor an innings through a mid-innings collapse (wickets falling 
around them while they remain not out).

### Position-weighted bowling wickets

Wickets are weighted by the dismissed batter's position in the order — a 
top-order wicket is valued higher than a tail-ender's, reflecting the relative 
difficulty of each dismissal.

### Hybrid scoring model

The final batting score blends 50% match-context-adjusted performance with 50% 
traditional season stats (average, strike rate) — ensuring players with strong 
raw output aren't undervalued simply because their best innings came in 
high-scoring matches where standing out relatively is harder.

### Qualification threshold

Players are only included in final rankings if they faced 50+ balls or bowled 
10+ overs across the season, avoiding small-sample distortion from one-off 
performances.
## Key Findings

### Player Impact Rankings

Top contributors to KKR's season-long performance, based on the hybrid impact model:

1. Sunil Narine — 16.51% overall contribution
2. Finn Allen — 12.58% overall contribution
3. Cameron Green — 9.94% overall contribution

### Win Contribution

Players with the highest share of impact specifically in matches KKR won:

1. Sunil Narine — 23.22% win contribution
2. Finn Allen — 19.02% win contribution
3. Kartik Tyagi — 9.81% win contribution



### Phase-Wise Gap Analysis

**Bowling Economy:**
- Powerplay: KKR 10.37 vs League Best (LSG) 7.57 — largest gap of the season
- Middle overs: KKR 9.05 — ranked 1st in the league
- Death overs: KKR 7.57 — ranked 1st in the league

**Batting Run Rate:**
- Powerplay: KKR 43.28 vs League Best (SRH) 58.33
- Middle overs: KKR 71 vs League Best (SRH) 80
- Death overs: KKR 55.35 vs League Best (PBKS) 72.53
## Auction Strategy

### 100% Retain

| Player | Reasoning |
|---|---|
| Sunil Narine | Most economical bowler in the IPL — anchors the bowling attack with elite control across phases |
| Rinku Singh | Proven finisher with the temperament and skill to close out tight chases |
| Finn Allen | Explosive top-order batter, sets the tone in the powerplay |
| Angkrish Raghuvanshi | Reliable middle-order batter who rotates strike well and scores through proper cricketing shots |
| Kartik Tyagi | Consistent wicket-taker, particularly effective in death overs |
| Harshit Rana | Experienced Indian pacer, brings control and reliability to the attack |
| Varun Chakravarthy | Despite an average season by his own standards, remains a proven matchwinner worth retaining |

### Review — Retain with Conditions

| Player | Reasoning |
|---|---|
| Cameron Green | Strong dual contributor with bat and ball, but ₹25.2 crore is an overpay relative to season output. Release only if a comparable all-rounder becomes available in the auction — otherwise retain, since KKR needs a genuine Russell-type all-rounder to balance the side |
| Anukul Roy | Impressive as a bowling option, useful lower-order batting depth, and available at a very low price — strong value retention |
| Tim Seifert | Performing well for New Zealand; solid option to retain as a backup opener |
| Vaibhav Arora | Average performance this season, but worth monitoring rather than releasing outright |
| Ajinkya Rahane | Currently a good captaincy option, but KKR should actively explore alternative long-term batter-captain options for the next 4–5 years rather than treating this as a permanent solution |

### Release

| Player | Reasoning |
|---|---|
| Rachin Ravindra | Not well suited to the demands of T20 cricket |
| Mustafizur Rahman | Bangladeshi players currently unavailable due to the Indian board's restrictions |
| Matheesha Pathirana | Frequently unavailable due to recurring injuries; rhythm and match sharpness are difficult to rebuild on return. At his price point, KKR should prioritize a fit, in-form Class A bowler instead |
| Rovman Powell | Has not justified his price tag; hasn't delivered in the finisher role KKR intended for him |
| Ramandeep Singh | Middle-order returns don't justify his ₹4 crore price tag |

### Uncapped Indian Player Retention

For uncapped Indian players not covered above, retention decisions should be based 
on net practice performance and domestic (Ranji Trophy / domestic T20) form, rather 
than IPL 2026 impact alone given limited game time.

## Auction Targets — What KKR Should Prioritize

Based on the phase-wise gap analysis and the retain/release decisions above, KKR's 
auction priorities for the next season are:

### 1. Specialist Powerplay Bowler (High Priority)
KKR's clearest statistical weakness — Powerplay economy of 10.37, ranked 7th in the 
league, against a league-best of 7.57. With Middle and Death overs already ranked 
1st, this is a targeted gap, not a full bowling rebuild. Target: a new-ball 
bowler with strong swing/seam control in the first 6 overs.

### 2. Opening Batting Partner for Finn Allen
KKR's Powerplay run rate (43.28) lagged the league's best (58.33) by a wide margin. 
Target: an opener who complements Allen's aggressive style — ideally a slightly 
more controlled aggressor to balance risk at the top of the order.

### 3. Two Middle-Order Batters
With Rovman Powell and Ramandeep Singh released, and win-contribution heavily 
concentrated in just two players (Narine and Allen combining for over 42% of 
winning impact), the middle order needs both depth and reliability. Target: 
at least one proven finisher and one steady anchor-type batter, rather than 
two players of the same profile.

### 4. Genuine All-Rounder (Conditional)
If a top-tier all-rounder becomes available at a reasonable price, KKR should 
pursue them as a potential like-for-like swap for Cameron Green, whose ₹25.2 
crore price tag is the squad's largest performance-to-price gap. If no suitable 
alternative emerges, retain Green — the team still needs his dual-threat role.

### 5. Long-Term Batter-Captain Option
While Ajinkya Rahane remains a capable current option, KKR should use this auction 
cycle to scout for a batter with captaincy potential who can lead the side for the 
next 4–5 years, rather than treating the captaincy as settled long-term.

### 6. Class A Fast Bowler (Replacing Pathirana)
Given Pathirana's recurring injury/availability issues, his auction slot should be 
redirected toward a fit, in-form frontline pacer rather than re-investing in an 
unreliable, high-price bowler.
### 7. Succession Planning for Sunil Narine's Bowling Role
Narine remains KKR's most economically effective bowler and, based on current 
form, is capable of performing at a high level for at least the next 2 IPL 
seasons. However, at 37, the squad carries meaningful risk from being this 
reliant on a single bowler for its Middle and Death overs strength. KKR should 
use the next 1-2 auction cycles to identify and develop a like-for-like spin 
option, allowing a gradual transition rather than a sudden gap when Narine's 
career winds down.