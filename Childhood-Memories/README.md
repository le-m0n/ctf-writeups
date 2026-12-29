# Childhood Memories

| Challenge Information | Details |
|---|---|
| Competition | UIUCTF 2026 |
| Category | OSINT |
| Challenge Author | DJ Wang |
| Tools | Google Lens, Google Search, YouTube |

## Challenge Description

> I used to watch this YouTuber all the time when I was younger. This is the only screenshot I still have.
>
> I remember the creator complaining somewhere in the series that the main character's fan voice actor sounded too bored. Since my childhood was a long time ago, he might have changed his channel name into something else.
>
> Can you help me find his original channel name?
>
> **Flag format:** `uiuctf{original_channel_name}`

![UIUCTF 2026 Childhood Memories challenge](./screenshots/01-challenge-description.png)

The challenge provides an image from an old fan-made game and a few memories about a YouTube playthrough. The objective is to identify the game, locate the relevant video, and use the clue in its description to find the creator's original channel name.

## 1. Download and Examine the Image

The attachment was downloaded from the challenge and opened for inspection. It contains a scene from an adventure game.

The image is the main starting point because it is the only visual evidence supplied in the challenge.

![Downloaded challenge image](./screenshots/02-downloaded-game-image.png)

## 2. Reverse Image Search

The image was submitted to Google Lens to identify the game or find other pages containing the same scene.

The search results identified the image as coming from **Broken Sword 2.5: The Return of the Templars**, a fan-made adventure game. This provided a useful game title to use in the next searches.

![Google Lens reverse image search](./screenshots/03-reverse-image-search.png)

## 3. Research the Main Character and Voice Actor

After identifying the game, searches were made for information about its main character, the character's voice actor, and YouTube videos discussing the game.

This approach did not immediately reveal the original channel name. However, it helped establish the game's character and voice-acting context, which could be used with the clue from the challenge description.

![Search results about the main character and voice acting](./screenshots/04-voice-actor-research.png)

## 4. Search YouTube for Older Videos

The challenge description mentions that the creator was watched during childhood. This suggests that the relevant video may be quite old.

YouTube was searched using the game title and related terms. Older uploads were given priority rather than focusing only on recent videos.

A relevant playthrough uploaded approximately **13 years ago** was found:

**Let's Play Broken Sword 2.5 - The Return of the Templars**

![YouTube search results](./screenshots/05-youtube-search-results.png)

## 5. Check the Video Description

The description of the older playthrough contained a clue matching the challenge:

> "Perhaps it's me, but the fan voice actor for George sounds bored."

This matched the challenge author's memory that the creator had commented on the main character's fan voice actor sounding bored.

The matching wording connected the video to the challenge and provided a stronger lead than the earlier general searches.

![Video description containing the voice-actor clue](./screenshots/06-video-description-clue.png)

## 6. Find the Creator's Original Channel Name

The YouTube channel associated with the relevant playthrough was then investigated.

The channel's current display name was searched together with terms such as **old channel name**. The search results revealed the channel's original name/handle, which matched the flag format requested by the challenge.

![Search for the channel's original name](./screenshots/07-old-channel-name-search.png)

## 7. Submit the Flag

The discovered original channel name was entered using the required format:

```text
uiuctf{original_channel_name}
```

The submission was accepted by the challenge platform.

![Flag entered for submission](./screenshots/08-flag-submission.png)

![UIUCTF accepted the flag](./screenshots/09-correct-submission.png)

## Flag

```text
uiuctf{awwlilmaggie}
```

## Tools Used

| Tool | Purpose |
|---|---|
| Google Lens | Identify the fan-made game from the supplied image |
| Google Search | Research the game, character, voice-acting clue, and channel history |
| YouTube | Find older playthrough videos and inspect their descriptions |

## Key Takeaways

- Reverse image search can identify the source of an unfamiliar image.
- Details in a challenge description can be used as search clues.
- Searching older video uploads can be useful when a challenge refers to childhood memories.
- Video descriptions may contain important clues that are not visible in the video title.
- A channel's current display name may differ from its original name or historical handle.
