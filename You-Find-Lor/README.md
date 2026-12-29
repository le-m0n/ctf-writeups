# You Find Lor

| Challenge Information | Details |
|---|---|
| Competition | Not specified in the available challenge material |
| Category | OSINT |
| Points | 1000 |
| Challenge Author | @d7yc |
| Status | Solved |
| Tools | Google Lens, Google Search, Google Maps, Instagram |

## Challenge Description

> He proposed to his wife at a very romantic place. A few years later, they welcomed their first child. Soo..... can you find his social media account and figure it out what's his daughter's favourite movie ah.

The challenge provides an image connected to a romantic location. The objective is to trace the photograph to its original online source, use the available public information to locate a related social-media account, and identify the favourite movie mentioned in a post.

![You Find Lor challenge description](./screenshots/01-challenge-description.png)

## 1. Extract the Attachment

The provided `You_Find_Lor.tar.gz` archive was downloaded and extracted. It contained a single image:

```text
dist-You Find Lor.png
```

The photograph shows a boat near a distinctive coastal landmark. The image itself does not directly reveal the person's social-media account, so reverse image searching is used to find where else the photograph appears online.

## 2. Reverse Image Search

The extracted photograph was uploaded to **Google Lens**.

Several matching results appeared. One of the strongest matches was **"Marriage proposal at sea"** from StreetViewFun. The result contained the same photograph and provided a route to the original image source.

![Google Lens exact-match results](./screenshots/02-google-lens-exact-matches.png)

## 3. Trace the Original Image and Location

The StreetViewFun result was opened to examine the photograph and its source attribution.

The attribution showed the location as **Faraglioni** and included a Google Maps / Street View capture date of **May 2017**. The same photograph was associated with the **Faraglioni sea stacks near Capri, Italy**.

This confirmed that the StreetViewFun result matched the challenge attachment and provided the next lead: the Google Maps contribution associated with the image.

The contributor's name and profile image are intentionally obscured in the public screenshots.

![StreetViewFun result with contributor identifier redacted](./screenshots/03-streetviewfun-result-redacted.png)

![Google Maps attribution with contributor identifier redacted](./screenshots/04-google-maps-attribution-redacted.png)

## 4. Cross-Check the Public Contributor Trail

The Google Maps contribution was followed to its public contributor profile. The profile and its public activity were used as a lead for locating another social-media account.

A matching account was then identified and cross-checked using publicly available profile information and older posts. This helped connect the original photograph's contributor trail with the account containing the clue requested by the challenge.

The adult's full name, profile image, and social-media handle are not reproduced here because they are not necessary to explain the solving process.

## 5. Locate the Favourite-Movie Clue

A public post associated with the cross-checked account showed a handwritten clipboard containing several facts. One section was labelled **Favourite Movie**.

For privacy, the screenshot below is cropped from the original evidence to show only that field. The child's face, name, account identifiers, and unrelated personal details are excluded.

![Favourite Movie field from the original post](./screenshots/05-favourite-movie-evidence.png)

The entry identifies the favourite movie as **Sea Beast**.

## 6. Final Answer

```text
Sea Beast
```

The answer was confirmed as the correct solution to the challenge.

## Investigation Chain

```text
Challenge attachment
       ↓
Extracted photograph
       ↓
Google Lens
       ↓
StreetViewFun matching result
       ↓
Faraglioni / Capri location attribution
       ↓
Google Maps contributor trail
       ↓
Related public social-media account
       ↓
Favourite Movie field
       ↓
Sea Beast
```

## Tools Used

| Tool | Purpose |
|---|---|
| Google Lens | Find matching copies of the supplied photograph |
| Google Search | Locate the original image source and research the location clue |
| Google Maps | Review the image attribution and contributor trail |
| Instagram | Examine the related public account and locate the relevant post |

## Key Techniques

- Reverse image search
- Image-source attribution tracing
- Geographic identification
- Public-profile cross-checking
- Cross-platform OSINT

## Privacy Note

This write-up minimizes personal identifiers. The adult's full name and social-media handle are omitted. The child's face and name are not included, and the evidence image is cropped to show only the relevant favourite-movie field. No AI-generated or reconstructed screenshots are used.
