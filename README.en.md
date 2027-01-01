<p align="center">
  <img src="media/en/hero.jpg" alt="SimLink: an in-game social post and the phone home screen">
</p>

<h1 align="center">A Social Phone Mod for The Sims 3</h1>

<p align="center"><a href="README.md">Chinese</a> | <b>English</b></p>

> [!CAUTION]
> English translation and language-specific adjustments are still in progress.

<p align="center">
<a href="#installation">Installation</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="https://github.com/augufox/SimLink/releases/tag/v3.0">Release notes</a>
</p>

## Overview

SimLink is a storytelling and social expansion for The Sims 3, made up of game packages and a Windows desktop app. It adds newspapers, a social feed, messages and Heart Signal to the in-game phone, along with Live Chat and Mind Reading.

- **Purpose**: To record what happens in town, let the news spread, and have it keep affecting what Sims say and do. Sims react to news, posts and messages according to their traits, relationships and history. Their reactions change relationships in the game and lead to new events.
- **Linked modules**: All modules share one town memory. Sims discuss newspaper reports in their chats and respond to them in posts. Dates, breakups and money transfers made by message take effect in the game.
- **Generated content**: AI writes the text from the current save, using Sim profiles, relationships, recent events and past chats. Players connect their own AI service.

## Features

<p align="center">
  <a href="#town-newspapers"><img src="media/en/nav-news.png" width="116" alt="Town Newspapers"></a>
  <a href="#social-feed"><img src="media/en/nav-moments.png" width="116" alt="Social Feed"></a>
  <a href="#messages"><img src="media/en/nav-messages.png" width="116" alt="Messages"></a>
  <a href="#live-chat"><img src="media/en/nav-talk.png" width="116" alt="Live Chat"></a>
  <a href="#mind-reading"><img src="media/en/nav-mind.png" width="116" alt="Mind Reading"></a>
  <a href="#heart-signal"><img src="media/en/nav-heart.png" width="116" alt="Heart Signal"></a>
  <a href="#desktop-app"><img src="media/en/nav-agent.png" width="116" alt="Desktop App"></a>
</p>

| Module | What it does | Installed with |
| --- | --- | --- |
| **Town Newspapers** | Four daily papers that report on the previous day in town | Core package |
| **Social Feed** | Sims post, like and comment, and the player can take part | Core package |
| **Messages** | Chats, money transfers, confessions, dates, visits and butler chores | Core package |
| **Live Chat** | Two Sims talk face to face, with their lines shown above their heads | Optional package |
| **Mind Reading** | Shows a Sim’s current thoughts, and sleep talk at night | Optional package |
| **Heart Signal** | Finds Sims by filters and scores how well two Sims match | Optional package |
| **Desktop App** | Event Log, Town Stories, past content and all settings | Desktop program |

## How the modules connect

Everything a module produces is written to the town memory, where the other modules can use it.

<p align="center">
  <img src="media/en/flow.jpg" alt="Diagram: events and Sim profiles from the game go into the town memory, which is used to generate newspapers, the social feed, messages, live chats, thoughts and town stories. The generated content becomes new memories, and dates, visits, romance, breakups and money transfers take effect in the game.">
</p>

| Module | Effect on the other modules |
| --- | --- |
| **Game events** | Provide material for the papers, posts, messages, live chats, thoughts and town stories |
| **Town Newspapers** | Reports become topics in Messages and Live Chat. Sims named in a report may respond with a post |
| **Social Feed** | Posts lead to likes, comments, response posts and private messages. Gossip Central can quote public posts |
| **Messages** | Dates, visits, romance, breakups and money transfers take place in the game and become new events. Chats carry over to Live Chat |
| **Live Chat** | Changes the relationship between the two Sims. Conversations carry over to Messages |
| **Mind Reading** | Draws on recent events, newspapers, posts and chats |
| **Heart Signal** | An accepted friend request adds the Sim to Messages |

Messages are private and never appear in the newspapers or the social feed.

The picture below shows the result of one breakup in Messages, in the relationship panel and in Mind Reading.

<p align="center">
  <img src="media/en/link.jpg" alt="A breakup in Messages, the relationship changed to Ex-Boyfriend, and the other Sim’s thoughts in Mind Reading">
</p>

## By the numbers

| Item | Count |
| --- | --- |
| **Game events** | 109 types, of which 108 can trigger a post directly |
| **NRaas StoryProgression stories** | 78 types |
| **Town memory** | 6 types of memory and 6 visibility levels. Each record keeps its source, the Sims involved and a confidence value |
| **Social Feed** | 24 subjects and 185 angles |
| **Messages from Sims** | 20 reasons to write first |
| **Actions by message** | 26, made up of 7 social actions and 19 butler chores |
| **Date venues** | 10 types |
| **Live Chat** | 4 modes, 45 kinds of topics and 12 intentions for autonomous chats |
| **Mind Reading** | 61 angles |
| **Heart Signal** | 85 traits and 15 personality dimensions in the score |
| **Town Stories** | 3 types, 3 lengths and 3 levels of adaptation |
| **Writing preferences** | 10, each edited separately |

## Structure

| Component | Runs in | Role |
| --- | --- | --- |
| **SimLink core package**<br>`SimLink.package` | Game | Collects Sim profiles and game events, shows the phone screens, and carries out dates, visits and transfers |
| **Optional packages**<br>`SimLink_*.package` | Game | Live Chat, Mind Reading and Heart Signal |
| **SimLink IO**<br>`SimLinkIO.package`, `SimLinkIO.asi` | Game | Reads and writes the local files shared by the game and the Agent |
| **SimLink Agent**<br>`SimLink.exe` | Windows | Organizes memories, calls the AI, stores data and manages past content and settings |

The in-game components never call the AI directly. All AI requests are sent by the Agent. Data is stored on the local computer, with a separate folder for each save and each map.

## Town Newspapers

The phone carries four papers. A new issue comes out at 03:15 every game day and covers the previous day in town. Each paper has its own subjects and style.

| Paper | Coverage |
| --- | --- |
| **Today’s Brief** | Major town news and milestones in residents’ lives |
| **Community Watch** | The neighborhood and community life |
| **Gossip Central** | Romance, breakups and relationship rumors |
| **Over Tea** | Family life, visits and lighter everyday stories |

<p align="center">
  <img src="media/en/news.jpg" alt="Today’s Brief and Gossip Central on the phone">
</p>

<details>
<summary>Show Community Watch and Over Tea</summary>
<br>
<p align="center">
  <img src="media/en/news2.jpg" alt="Community Watch and Over Tea on the phone">
</p>
</details>

- **Sources**: Game events and NRaas stories. Gossip Central can also quote public posts.
- **Effects**: Reports come up in Sims’ chats, posts and thoughts.
- **On the desktop**: Browse back issues, generate the papers for a past day, export them and change each paper’s style.
- **Subscription**: Can be paused and resumed at any time.

## Social Feed

Sims post about their experiences and daily lives, and respond to newspaper reports and to each other’s posts. The player can post, like, comment and reply to other comments.

<p align="center">
  <img src="media/en/moments.jpg" alt="The feed, and one post with its likes, comments and replies">
</p>

| Item | Details |
| --- | --- |
| **Subjects** | 24 subjects and 185 angles |
| **Event triggers** | 108 types of game events can trigger a post directly. 16 of them can also lead to follow-up posts |
| **Authors** | Friends, family and social contacts of the active Sims |
| **Everyday posts** | 4 per game day by default, adjustable from 0 to 12. The same author waits 12 hours by default |
| **Interactions** | Up to 8 likes and 3 comments on each automatic post by default |
| **Automation** | Automatic posts, likes and comments are set separately for each active Sim. Active Sims don’t post automatically by default |
| **Batch generation** | Generates posts for a range of days, or for the last 7 game days by default |

<details>
<summary>Show all 24 subjects</summary>
<br>
Daily life, reflections, opinions, relationships, family, home life, parenting, pets, careers, school, skills and hobbies, creative work, harvests, shopping, food and leisure, travel, weather, star signs, celebrity, supernatural life, current wishes, lifetime wishes, responses to the news, responses to other posts.
</details>

## Messages

One-to-one chats with other Sims. Replies take into account the Sim’s traits, mood, job, location, current activity, relationship with the player’s Sim and past chats.

### Chatting

<p align="center">
  <img src="media/en/chat.jpg" alt="Two chats in Messages: one started by the player, one started by another Sim">
</p>

- **Adding contacts**: Click another Sim in the game and choose to add them as a contact. Sims who are close to the active Sim, or score high in Heart Signal, may also send a friend request, which the player can accept or decline.
- **Contact settings**: Automatic replies and messages sent first can be turned off for each contact.
- **Messages from Sims**: Sims can write first for 20 reasons.

| Category | Reasons |
| --- | --- |
| **Everyday** | Checking in, small talk, venting, comforting, asking for advice, sharing good news, congratulating |
| **Around town** | Discussing the papers, responding to a post, clearing up a rumor, talking about other Sims’ love lives |
| **New contacts** | First message, greeting after a friend request is accepted |
| **Money and gifts** | Everyday transfers, holidays, birthdays, engagements, weddings, new babies |
| **Romance** | Confessing feelings |

### Money and gifts

<p align="center">
  <img src="media/en/money.jpg" alt="A money transfer and a holiday gift in Messages">
</p>

- **Transfers**: Sent with a chat command, which is shown as a hint in the empty text box. The amount is taken from the household funds, and a note can be added. Nothing is deducted if the funds are too low.
- **Gifts**: Close Sims send money on holidays and birthdays, and for engagements, weddings and new babies. The amount is added to the household funds.

### Confessions and romance

<p align="center">
  <img src="media/en/love.jpg" alt="Receiving a confession and making one, with the relationship updated after it is accepted">
</p>

- **Receiving a confession**: Accept or decline within 3 game days. After a refusal, the same Sim won’t confess again for 7 game days.
- **Making a confession**: The other Sim answers according to their traits, the relationship and their history.
- **Relationship changes**: Starting or ending a relationship in Messages changes it in the game.

### Dates and visits

<p align="center">
  <img src="media/en/visit.jpg" alt="An invitation in Messages, and the Sim visiting in the game">
</p>

- **Dates**: 10 types of venues: gyms, libraries, parks, beaches, pools, restaurants, cafés, bars, dance clubs and art galleries.
- **Visits and overnight stays**: Invite a Sim home, go to their place, or stay the night.
- **Conditions**: The game decides whether the plan works out, based on what the other Sim is able to do at that time.

### Butler

Households with a butler can assign 19 chores by message, including cleaning, repairs, cooking, laundry, looking after children, feeding pets, watering, weeding, cleaning the fish tank and taking out the trash. If a chore can’t be done, the butler explains why.

## Live Chat

> Optional package `SimLink_LiveChat.package`

Click another Sim to start a face-to-face conversation. Each line appears in a bubble above the speaker’s head.

<p align="center">
  <img src="media/father-en.gif" alt="Two Sims talk by a door while speech bubbles appear above their heads">
</p>

| Mode | How it works |
| --- | --- |
| **Line by line** | The player writes every line for the active Sim |
| **Automatic** | The player writes the opening, and both Sims continue from there |
| **By topic** | The player sets a topic for the conversation |
| **Casual chat** | The Sims open with one of 45 kinds of topics |

<p align="center">
  <img src="media/en/live.jpg" alt="A face-to-face conversation, and the relationship change after it">
</p>

- **Relationship changes**: A conversation can improve or damage the relationship between the two Sims.
- **Autonomous chats**: When turned on, Sims start conversations by themselves with one of 12 intentions. Frequency and who starts can be adjusted.
- **Conversation history**: Saved on the desktop by location.

## Mind Reading

> Optional package `SimLink_InnerWhispers.package`

Shows what a Sim is thinking at the moment. It works on toddlers and older Sims, and takes into account their activity, mood, needs, relationships and recent experiences, with 61 angles in all. When a Sim is asleep, their sleep talk is shown instead.

<p align="center">
  <img src="media/en/mind.jpg" alt="A pillow fight in the game, with Lali Alto’s thoughts at the top right"><br>
  Lali Alto’s thoughts during a pillow fight
</p>

<p align="center">
  <img src="media/en/mind2.jpg" alt="A Sim writing in the kitchen, with Lopita Alto-Torres’s thoughts at the top right"><br>
  Lopita Alto-Torres’s thoughts while writing a novel
</p>

<p align="center">
  <img src="media/en/mind3.jpg" alt="A Sim asleep in a bedroom, with Lola La Rosa’s sleep talk at the bottom left"><br>
  Lola La Rosa talking in her sleep
</p>

- **Automatic thoughts**: Off by default. When turned on, the range of Sims and the frequency can be adjusted.
- **History**: 500 entries are kept by default, and can be browsed and searched by Sim.

## Heart Signal

> Optional package `SimLink_HeartSignal.package`, no AI needed

Finds Sims by filters and scores how well they match. Scores are calculated in the game. They are based mainly on traits, and also count money, career, skills, celebrity and star signs.

<p align="center">
  <img src="media/en/heart.jpg" alt="The Heart Signal search and match ranking screens">
</p>

- **Search**: Filter by traits (up to 5), gender, age and whether the Sim is single.
- **Match ranking**: Three lists, for the Sims you like most, the Sims who like you most and the best mutual matches. Each list shows the top three.

<p align="center">
  <img src="media/en/heart2.jpg" alt="Sim details in Heart Signal, before and after adding the Sim as a friend">
</p>

- **Sim details**: Relationship status, career, favorites and traits, with a separate score for each side.
- **Friend requests**: Once accepted, the Sim can be called, met in person and contacted through Messages.

## Desktop App

The Agent is SimLink’s Windows app. It organizes memories, calls the AI and stores data, and needs to run in the background during play. Newspapers, posts, messages, thoughts and conversations can all be viewed and managed here.

### Event Log

Records 109 types of game events, including promotions, moves, romances, breakups, starting school and growing up. Events can be browsed by day, or searched by Sim, event or place. With NRaas StoryProgression installed, the full core package also records 78 types of NRaas stories.

<p align="center">
  <img src="media/en/event.jpg" alt="The Agent’s Event Log page">
</p>

### Town Stories

Writes fiction based on the records of a save. Settings include the days to cover, the lead, the supporting cast, the style and a line of guidance. Sources are events, NRaas stories, posts, newspapers, Sim profiles and messages.

<p align="center">
  <img src="media/en/story.jpg" alt="The Agent’s Town Stories page">
</p>

| Option | Choices |
| --- | --- |
| **Type** | Slice of life, relationship story, character journey |
| **Length** | Short 1,500–2,500, medium 4,000–6,000, long 8,000–12,000 (counted in Chinese characters) |
| **Adaptation** | Close to the record, reasonable adaptation, free adaptation |

Medium and long stories are proofread once after the first draft. Stories are stored with the save and can be exported as TXT or Markdown.

### Common settings

| Setting | What it does |
| --- | --- |
| **Follow the save** | Detects the current save, and stores content separately for each save and map |
| **Rollback records** | After loading an earlier point in a save, later chats and posts are moved here and no longer affect the current story |
| **Writing preferences** | 10 sets of writing instructions can be edited, and each map can have its own era and customs |
| **Relationship sync** | Lets messages and posts affect relationship scores in the game. Off by default |

## Installation

### Requirements

- The Sims 3 for Windows
- An AI service that is compatible with the OpenAI API, and its API key

### Placing the files

Close the game and back up the saves. Extract the installation package when the English release is available. The folder names inside are in Chinese and start with a number.

| File | Where it goes | Notes |
| --- | --- | --- |
| `SimLinkIO.package` | `Mods\Packages` | Required |
| `SimLink.package` | `Mods\Packages` | Core package for games with NRaas StoryProgression |
| `SimLink_WithoutNRaas.package` | `Mods\Packages` | Core package for games without it. **Install only one of the two** |
| Optional packages | `Mods\Packages` | Live Chat, Mind Reading and Heart Signal, as needed |
| `SimLinkIO.asi` | `Game\Bin` | Required. Goes next to `TS3W.exe` or `TS3.exe` |
| `ddraw.dll` | `Game\Bin` | ASI loader. Not needed if another one is installed |
| `SimLink.exe` | Any permanent folder | The Agent |

- In the ZIP, folder `00` holds SimLink IO and the ASI loader, folder `01` holds the game packages, and folder `02` holds the desktop app.
- `Mods\Packages` is inside `Documents\Electronic Arts\The Sims 3`. The last folder is named in the language of the game.
- `Game\Bin` is in the folder where the game is installed.

After placing the files, delete `scriptCache.package` from the `The Sims 3` folder. The game will create it again. If Tiny UI Fix is installed, its patch has to be regenerated as well.

### First start

The current release is in Chinese. Button names here are provisional English translations.

1. Open `SimLink.exe`, go to **Settings → API Settings**, and fill in the API key, the API base URL and the model name.
2. Click **Test Connection**. When it succeeds, save and click **Start Backend** at the top.
3. In the game, click the phone carried by the active Sim and choose **Check Phone**.

### Upgrading

Upgrading to v3.0 requires a manual install. Replace the old Agent and SimLink packages, and delete `00_SimLink_PathProvider.package`. SimLink no longer needs S3SE or Battery Utility. They can stay if other mods use them.

When a later version is available, the icon next to the version number at the bottom left of the Agent turns green. Close the game, stop the backend and click the icon to update.

## FAQ

<details>
<summary><b>Does it work without an API key?</b></summary>
<br>
Heart Signal and the Event Log do. Newspapers, posts, messages, Live Chat, Mind Reading and Town Stories are written by AI and need an API key.
</details>

<details>
<summary><b>The connection test fails</b></summary>
<br>
Check the API key, the URL and the model name. If the provider only supports Chat Completions, the API base URL has to end with <code>/chat/completions</code>.
</details>

<details>
<summary><b>A message gets no reply</b></summary>
<br>
Check that the Agent shows the backend as running, and that automatic replies are on for the contact. Once a reply has been generated, reopen the chat to see it. If nothing arrives, check the activity log, where failed tasks are marked in red.
</details>

<details>
<summary><b>The phone doesn’t open, or still looks like the old version</b></summary>
<br>
Close the game. Make sure only one core package is installed, remove old or duplicate SimLink packages, and delete <code>scriptCache.package</code>. If Tiny UI Fix is installed, regenerate its patch.
</details>

<details>
<summary><b>The game reports that it isn’t connected to SimLink IO</b></summary>
<br>
Check that <code>SimLinkIO.asi</code> and an ASI loader such as <code>ddraw.dll</code> are in <code>Game\Bin</code>, and that <code>SimLinkIO.package</code> is in <code>Mods\Packages</code>. Then restart the game.
</details>

<details>
<summary><b>How to reduce API costs</b></summary>
<br>
Pause the newspapers, turn off messages sent first and automatic thoughts, and lower the number of everyday posts.
</details>

## Costs and privacy

- SimLink is free. AI usage is charged by the chosen provider.
- To generate content, the relevant Sim profiles, events and chats are sent to the AI service set up by the player. Please don’t enter private information from real life.

## Sharing and feedback

**Free to share. Resale is not allowed.**

- Email: [everla5t1ng@qq.com](mailto:everla5t1ng@qq.com)

<sub>Pictures are composed from Chinese gameplay, with the text translated for this page.</sub>
