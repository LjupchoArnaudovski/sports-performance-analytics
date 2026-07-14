# Scouting Report — Pobeda Maalo FC
*Prepared from the FIFA 21 player dataset · data-driven shortlist*

## 1. The brief
Pobeda Maalo FC build through midfield but lack a ball-progressor. Target profile: a **Creative Playmaker**, transfer fee **≤ €35.0M**, **age ≤ 24**, with resale upside.

## 2. Method (one paragraph)
From the top-2,000 FIFA 21 players we modelled 1,749 outfield players. A market-value model (best: **Gradient Boosting**, test MAE **€2.11M**) predicts each player's worth from their on-pitch skills, and K-Means clustering (5 archetypes) groups players by play style. We filtered the **Creative Playmaker** archetype to the budget/age limits and ranked by quality, potential, under-pricing and youth.

## 3. Recommended shortlist
| # | Player | Age | Club | OVR | POT | Asking | Model value | Model÷Asking |
|---|--------|-----|------|-----|-----|--------|-------------|--------------|
| 1 | **A. Davies** | 19 | FC Bayern München | 81 | 89 | €22.5M | €25.6M | 1.14 🟢 |
| 2 | **K. Laimer** | 23 | RB Leipzig | 82 | 86 | €26.0M | €34.3M | 1.32 🟢 |
| 3 | **A. Hakimi** | 21 | Inter | 83 | 88 | €35.0M | €29.0M | 0.83 🔴 |
| 4 | **D. Alli** | 24 | Tottenham Hotspur | 83 | 87 | €34.0M | €36.1M | 1.06 🟢 |
| 5 | **Renan Lodi** | 22 | Atlético Madrid | 81 | 87 | €21.5M | €23.5M | 1.09 🟢 |
| 6 | **O. Zinchenko** | 23 | Manchester City | 80 | 85 | €17.5M | €23.6M | 1.35 🟢 |
| 7 | **Cucurella** | 21 | Getafe CF | 81 | 89 | €26.5M | €21.3M | 0.80 🔴 |
| 8 | **H. Aouar** | 22 | Olympique Lyonnais | 81 | 89 | €26.0M | €22.0M | 0.85 🔴 |

**Top recommendation: A. Davies** (19 y/o, FC Bayern München) — best blend of current quality, ceiling and price. 🟢 = model values the player above his asking price (a potential bargain); 🔴 = priced above what his skills justify, negotiate hard.

## 4. Breakout watchlist (multi-season)
Young players whose rating rose fastest over the last 3 editions — ones to track even if not signing now:

| Player | Age | Rating then→now | Growth | Potential |
|--------|-----|-----------------|--------|-----------|
| A. Wan-Bissaka | 22 | 55→83 | +28 | 88 |
| E. Haaland | 19 | 58→84 | +26 | 92 |
| J. Sancho | 20 | 63→87 | +24 | 93 |
| E. Eze | 22 | 53→75 | +22 | 83 |
| T. Koopmeiners | 22 | 57→78 | +21 | 84 |
| F. Onyeka | 22 | 53→74 | +21 | 81 |

## 5. Caveats
Ratings are EA's estimates, not match data; the model shortlists rather than sets final fees. Use it to focus scouting time, then confirm with video, fitness and character checks.