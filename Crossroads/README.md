# Crossroads

| Challenge Information | Details |
|---|---|
| Competition | L3AK CTF 2026 |
| Category | OSINT |
| Difficulty | Beginner |
| Challenge Author | Eternal ||
| Tools | Google Search, Google Maps, Browser Developer Tools |

## Challenge Description

> A breathtakingly scenic intersection! I hope we can get cell service out here.

The challenge provides a panoramic street-level image and asks for the exact location shown. The objective is to identify the intersection and submit its coordinates through the challenge map.

![Crossroads challenge description](./screenshots/01-challenge-description.png)

## 1. Examine the Challenge Panorama

The panorama shows a rural intersection surrounded by open land and mountains. Visible details such as road signs, utility poles, fences, and the shape of the roads provide useful clues for identifying the location.

The road layout is especially important. The image appears to show several roads meeting at one point, so the search should focus on finding an intersection with a similar arrangement.

![Original challenge panorama](./screenshots/02-original-challenge-panorama.png)

![Road and sign details](./screenshots/03-panorama-road-features.png)

## 2. Identify the Road and General Area

A phone number visible in the scene was searched together with the road name **Trail Creek Road**. The search results connected the clue with Trail Creek Realty in Mackay, Idaho.

This provided a starting point for the location search. A separate search for Trail Creek Road also helped confirm that the road is in Idaho.

![Trail Creek Road search results](./screenshots/04-trail-creek-road-search.png)

The road was then opened in Google Maps to examine its route and surrounding intersections.

![Trail Creek Road on Google Maps](./screenshots/05-trail-creek-road-map.png)

## 3. Inspect How the Challenge Map Checks Coordinates

The challenge map accepts a pinned location and sends the selected coordinates to the website.

To understand the format of the submission, the browser's Developer Tools were opened and the **Network** tab was selected. After placing a pin on the map, the related request appeared in the Network panel.

The request was inspected to identify the coordinate values sent by the map. Using **Copy as fetch** made it possible to reuse the same request structure while supplying the coordinates of the location identified on Google Maps.

![Browser Developer Tools Network tab](./screenshots/06-devtools-network-tab.png)

![Location coordinates in the request payload](./screenshots/07-network-request-payload.png)

## 4. Find the Matching Four-Way Intersection

With Trail Creek Road identified, the next step was to compare the road layout in Google Maps with the panorama.

The search focused on finding a point along Trail Creek Road where **four road sections meet at the same intersection**. This was an important visual clue: the correct location needed to match not only the road name and general area, but also the number and direction of the connecting roads shown in the challenge image.

A matching four-way intersection was identified near **Old Chilly Road**. The surrounding road arrangement and landscape were consistent with the panorama.

Google Maps provided the following coordinates for the selected point:

```text
44.064617, -113.878757
```

![Matching Trail Creek Road intersection and coordinates](./screenshots/10-trail-creek-intersection-coordinates.png)

## 5. Submit the Identified Coordinates

The copied location request was reused with the coordinates of the matching intersection:

```text
44.064617, -113.878757
```

The request was submitted through the browser Console. The response confirmed that the selected location was correct and returned the flag.

![Successful location submission response](./screenshots/11-successful-request-response.png)

## 6. Verify the Location

The selected point was checked again using Google Maps Street View.

The road layout and surrounding scenery were compared with the original challenge panorama. This provided an additional visual check that the identified intersection was the correct location.

![Street View of the identified Trail Creek Road intersection](./screenshots/12-final-location-street-view.png)

## Flag

```text
L3AK{S1gNs_M4k3_051Nt_RaTh3R_SimPLE!}
```

The flag was submitted to the L3AK CTF challenge platform and accepted.

![L3AK CTF challenge solved](./screenshots/13-challenge-solved.png)

## Tools Used

| Tool | Purpose |
|---|---|
| Google Search | Research the road name and geographic clues |
| Google Maps | Locate Trail Creek Road and identify the matching four-way intersection |
| Google Street View | Compare the real-world location with the challenge panorama |
| Browser Developer Tools – Network | Inspect the location submission request and coordinate payload |
| Browser Developer Tools – Console | Submit the identified coordinates using the copied request |

## Key Takeaways

- Road signs, landscape features, and road layouts can provide useful geolocation clues.
- Matching the number and direction of roads at an intersection helps narrow down an exact location.
- Google Maps can be used to compare candidate intersections with a challenge panorama.
- Browser Developer Tools can reveal the coordinate format used by a web-based location challenge.
- Street View provides a useful final check against the original image.
