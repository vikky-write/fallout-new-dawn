# Multiplayer in Fallout New Dawn

Adapted from IGoR_puir 13.0.5, including its State Sizing events, war goals, PlayerGrants, research schools, national values and PDM subject release. Use the same Fallout build on every client. The donor mod is not needed at runtime.

## Player tools

Choose **Show multiplayer tools** under Decisions. Hiding the menu leaves policies and cooldowns intact.

- Grants let players request money or military supplies from other human countries at peace with them. Recipients can decline, choose a shipment or opt out. Requests have a seven-day cooldown.
- Remove non-accepted bureaucrats converts bureaucrats outside the primary and accepted cultures to artisans in every owned province. Each player has a separate ten-year cooldown.
- RGO changes are disabled.
- Release Vassal lists eligible Fallout subjects and excludes substates.
- Civilized countries can change research schools. National values add Education, Diplomacy and Productivity alongside Fallout's existing choices. Each new choice uses Order's mobilization rates.

The host console, observer wars, historical scenario decisions and China-specific treaty ports are excluded. No host tag or extra inhabited province is required.

## National focuses

IGoR_puir's six tiers replace the original national focus menu. Tier 1 is available at the start. Associationism, Phenomenalism, Experimental Psychology, Psychoanalysis and Behaviorism unlock tiers 2 through 6 in order through inventions and follow-up events. Each tier contains eleven focuses. The mining and farming bonuses affect efficiency without changing the goods produced.

## State population

Starting markers are set in 1836 province history, excluding the six frontier regions. Annual checks begin in 1837 and use a 365-day cooldown. Countries at war retain their markers. A country skipped during war is eligible again at the next peacetime sweep. An AI normally runs the census. In an all-human session a player can receive the census notice.

Each owned part of a state gets one non-releasable marker core. National cores remain intact. Thresholds use the game's total_pops trigger. Each column is an inclusive minimum. Tiny covers everything below Small.

| Years | Small | Medium | Large | Huge |
| --- | ---: | ---: | ---: | ---: |
| Before 1870 | 100,000 | 400,000 | 700,000 | 1,000,000 |
| 1870-1899 | 150,000 | 600,000 | 1,000,000 | 1,500,000 |
| From 1900 | 200,000 | 800,000 | 1,400,000 | 2,000,000 |

TIN, SMA, MED, LRG and HUG select the matching Acquire State, Acquire Core State, Place in the Sun, Free Peoples and Demand Concession goals. The donor's peace cost factors rely on PEACE_COST_PRESTIGE = 4000 and po_remove_prestige. Keep the CB file and its matching defines together.

## Multiplayer checks

1. Start in 1836 and confirm the six regions containing provinces 3, 5, 108, 134, 144 and 202 are unowned before unpausing. Inspect a split state and confirm each owned province has one size marker alongside any national cores.
2. Compare two non-capital states of different sizes in the war-goal picker. Confirm each can only be selected at its own tier and compare peace costs. Test Negotiated Transfer between two human countries.
3. Send a grant request, decline one and accept another. Compare both stockpiles. Confirm no host tools appear.
4. Keep a country at war through the next census, then check the markers after peace and the next sweep.
