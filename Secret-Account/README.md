# Secret Account

| Challenge Information | Details |
|---|---|
| Competition | UIUCTF 2026 |
| Category | OSINT |
| Challenge Authors | Emma & DJ |
| Tools / Platforms | Instagram, Roblox, Dolphin Rader |

## Challenge Description

> Here is Bink's Instagram profile, can you find his secret Instagram account?
>
> **Flag format:** `uiuctf{}`

![UIUCTF Secret Account challenge](./screenshots/01-challenge-description.png)

The challenge begins with a public Instagram profile and asks for the account owner's secret Instagram account. The investigation follows clues from the profile's connections and activity, then uses a related Roblox account to discover an earlier username.

## 1. Examine the Given Instagram Profile

The challenge provides a link to Bink's Instagram profile. The profile contains limited information, so the investigation starts by checking the visible connections and activity rather than relying on the profile description alone.

![Initial Instagram profile](./screenshots/02-initial-instagram-profile.png)

## 2. Check the Linked Account

The profile's suggested and connected accounts provide another possible lead. One account, identified in the challenge material as a girlfriend's account, is selected for further investigation.

The account's public posts, likes, and comments may contain clues that connect it to other platforms or usernames.

![Following list showing the linked account](./screenshots/03-following-list.png)

![Linked Instagram account](./screenshots/04-linked-account.png)

## 3. Review Posts, Likes, and Comments

The linked account is examined for interactions that may reveal shared interests or other online identities. Rather than looking only at the profile itself, the investigation checks the account's visible activity.

Dolphin Radar is used to review available post and like information. A Roblox-related post is identified as a useful lead.

![Post and like investigation](./screenshots/05-liked-posts-investigation.png)

## 4. Follow the Roblox Clue

The Roblox-related activity provides a route to another username. The video/post is examined for the account name associated with it, and the username is used as a search clue on Roblox.

![Roblox-related post](./screenshots/06-account-posts.png)

![Roblox video clue](./screenshots/07-roblox-video-clue.png)

## 5. Search for the Username on Roblox

The username found through the activity is searched on Roblox. The search results contain several similar accounts, so the matching profile must be checked rather than selecting an account based on a similar name alone.

![Roblox search results](./screenshots/08-roblox-search-results.png)

## 6. Check the Roblox Profile's Previous Usernames

After locating the relevant Roblox profile, the profile's additional options are opened to inspect its previous usernames.

The username history provides an older name associated with the account. This is the key link between the Roblox profile and the final Instagram search.

![Roblox profile](./screenshots/09-roblox-profile.png)

## 7. Identify the Secret Instagram Account

The previous Roblox username was searched on Instagram, leading to an account with the username `iprotecthyrule`.

The account's bio contains the description **"my secret account"**, confirming that it matches the challenge objective.

The profile also contains a post, providing additional visual evidence of the account.

![Secret Instagram profile](./screenshots/10-secret-instagram-profile.png)

## 8. Retrieve the Flag

The account's bio explicitly displays the flag:

![Flag displayed in Instagram bio](./screenshots/11-secret-account-flag.png)

The recovered flag is:

`uiuctf{h1dd3n_byru13_acc0unt_0x7A3D1986}`

## 9. Flag Submission

The recovered flag was submitted to the UIUCTF challenge platform.

The platform confirmed that the flag was correct and that the challenge had been successfully solved.

![UIUCTF flag accepted](./screenshots/12-uiuctf-flag-accepted.png)

## Flag

```text
uiuctf{h1dd3n_byru13_acc0unt_0x7A3D1986}

```

## Tools & Platforms

| Tool / Platform | Purpose |
|---|---|
| Instagram | Examine the supplied profile, linked account, and search for the previous username |
| Dolphin Radar | Review visible account activity and post interactions |
| Roblox | Investigate the related username and inspect previous usernames |

## Key Takeaways

- Public profile connections can provide useful starting points for OSINT investigations.
- Likes, comments, and shared interests can reveal leads that are not obvious from a profile page.
- A username used on one platform may help locate an account on another platform.
- Previous-username information can connect an account's current identity with an older online name.
- Similar usernames should be checked against additional clues before treating them as a match.
