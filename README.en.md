[Chinese](README.md) | **English**

![English translation and language-specific adjustments are still in progress.](media/translation.png)

# SimLink for The Sims 3

SimLink expands town storytelling and social gameplay. Sims can hear about what happens around town and respond based on their personalities, relationships and experiences. Read the papers, browse the social feed and text other Sims from the in-game phone. Use the desktop Agent to view history, generate stories and manage automation.

**Features share context.** Events covered by the town papers can come up in conversation or inspire posts. A text can lead to someone coming over or heading out to meet you. Earlier conversations and social posts can inform later interactions and Town Stories. What a Sim says depends on what they know, who they’re talking to and what’s happening at the time.

| Component | Role |
| --- | --- |
| Core mod | Adds the SimLink phone apps and records Sims and town events. Comes in editions with and without NRaas StoryProgression support. |
| SimLink IO | Passes save data and action requests between the game and the Agent. |
| Windows Agent | Connects to your chosen AI service, manages save data and settings, shows history and generates content, including Town Stories. |
| Optional mods | Live Chat, Mind Reading and Inner Thoughts, and Heart Signal. |

[Download v3.0 for Windows](https://github.com/augufox/SimLink/releases/download/v3.0/SimLink_v3.0.zip) · [Installation](#installation) · [Release notes](https://github.com/augufox/SimLink/releases/tag/v3.0)

## 1. Town Newspapers

With subscriptions enabled and the Agent running, the previous day’s edition starts generating at **03:15 in-game**. It reaches the phone when generation finishes. The Agent can browse past issues, generate an edition for a specific day, export it and adjust each paper’s editorial voice.

| Paper | Focus |
| --- | --- |
| Today’s Brief | Major town events and milestones in residents’ lives |
| Community Watch | Neighborhood changes and community life |
| Gossip Central | Romance, breakups and relationship gossip |
| Over Tea | Family visits, routines and lighter stories |

![Four newspaper panels with English text from the featured stories](media/press-en.png)

*Fig. 1 · The four papers from the same issue. The articles are translated from the original Chinese.*

## 2. Social Feed

Sims post about things that happen to them, stories in the papers, and people in their social circle. They can address someone indirectly or share their interests and routines. Post, like, comment or reply from the phone or the Agent. Automatic posts, likes and comments for your active Sims have separate controls.

<img src="media/moments-en.png" alt="Social posts and replies translated inside the screenshot" width="928">

*Fig. 2 · The feed and a thread of comments.*

## 3. Messages

Switch between active Sims to browse their contacts and send texts on the phone or in the Agent. Replies can draw on the recipient’s personality, relationships, location, activity, mood and recent chats. Contacts can also message you first. Send money from household funds, receive holiday gifts, respond to a confession or invite someone over or out to a venue. The other Sim needs to agree and the game must allow the visit. You can accept, decline or ask for time to consider a confession.

<img src="media/sms-full-en.png" alt="The contact list and a full chat view, shown in English" width="868">

*Fig. 3 · The contact list and the full chat interface.*

| Receiving a holiday gift | Sending money and getting a reply |
| --- | --- |
| ![A §420 holiday gift with translated text](media/receive-en.png) | ![A §250 transfer with the recipient’s reply translated](media/send-en.png) |
| *Fig. 4 · An incoming holiday gift worth §420.* | *Fig. 5 · The recipient teases you, then accepts the §250.* |

| Responding to a confession | Inviting someone over |
| --- | --- |
| ![A translated confession and response](media/confess-en.png) | ![A translated invitation to come over](media/invite-detail-en.png) |
| *Fig. 6 · An excerpt from a confession and the player’s reply.* | *Fig. 7 · Changing the invitation to the player’s home.* |

<img src="media/visit-en.png" alt="English translation inside the game’s notification confirming the visit" width="637">

*Fig. 8 · The game confirms that Cody has agreed to come over.*

## 4. Live Chat

Install the Live Chat add-on to choose how conversations play out. Write each turn yourself, let the Sims continue automatically, give them a topic, or select Casual Chat to let them open on their own. Conversation bubbles appear in the game. The Agent keeps a history by location and lets you adjust how often autonomous chats happen.

![Lali and Dixie talk about Lali’s father, with English text in their conversation bubbles](media/father-en.gif)

*Fig. 9 · A topic-led conversation about Lali’s father.*

## 5. Mind Reading and Inner Thoughts

Install the Mind Reading add-on and select a Sim to see what’s on their mind. Enable automatic thoughts to get occasional glimpses prompted by what’s happening in the game. The Agent can search the history by Sim.

![English text inside Dixie’s thought notification](media/thought-en.png)

*Fig. 10 · Dixie’s reaction to a ghost story.*

| Writing | Dreaming |
| --- | --- |
| ![English text inside the writer’s thought notification](media/writing-en.png) | ![English text inside the dream notification](media/dream-en.png) |
| *Fig. 11 · A writer revises the opening of a novel.* | *Fig. 12 · A sleeping Sim asks Rubén to stay.* |

## 6. Heart Signal

Filter residents by trait, age, gender and relationship status, and browse one-way and mutual matches. Profiles show relationship status, work, interests, traits and compatibility scores. Send a friend request from the profile to unlock calling and invitations once you become friends. Search and compatibility scores are calculated in the game without an AI call.

| Before adding a friend | After becoming friends |
| --- | --- |
| ![English labels above the disabled call and invite controls](media/heart-before-en.png) | ![English labels above the enabled call and invite controls](media/heart-after-en.png) |
| *Fig. 13 · The friend request button is available.* | *Fig. 14 · Calling and invitations are available. The two captures use different Sims to show each state.* |

## 7. Town Stories

Choose a date range, a lead Sim or household, supporting characters, a style and length in the Agent. Add a prompt to guide the story. It can draw on town events, relationships, the lead Sim’s message memories and their social posts. Stories are saved with the current save and can be exported as TXT or Markdown.

## Installation

1. Close the game and Agent, back up your save and extract the [v3.0 ZIP](https://github.com/augufox/SimLink/releases/download/v3.0/SimLink_v3.0.zip).
2. In `00_前置文件`, put `SimLinkIO.package` in your Sims 3 user folder under `Mods\Packages`. Put `SimLinkIO.asi` in the game installation’s `Game\Bin`, next to `TS3W.exe` or `TS3.exe`. Skip the optional `ddraw.dll` if you already have a working ASI loader.
3. In `01_Mod`, choose **one** core package. Use `SimLink.package` with NRaas StoryProgression or `SimLink_WithoutNRaas.package` without it. Place it in `Mods\Packages`. Add any of the three optional packages from `02_选装` there too.
4. If upgrading, replace the old Agent and installed SimLink packages. Remove `00_SimLink_PathProvider.package`. Other mods may still need Battery Utility or S3SE. Delete `scriptCache.package` from your Sims 3 user folder after manual installation. If you use Tiny UI Fix, regenerate its patch.
5. Run `02_Agent\SimLink.exe`. Under **设置 → API 设置**, enter your API key, base URL and model. Select **测试连接** to test, save, then **启动后台运行** to start the background service. Leave it running while you play.
6. Load your save and select **查看手机** on your Sim’s phone. Use **检测最新存档** in the Agent if you need to check which save is active.

Install v3.0 manually the first time. The Agent checks for updates at startup. When the download icon beside the version turns green, close the game, stop the background service and click the icon to choose components.

**Free to share. Please don’t resell SimLink.** Your AI provider may charge for usage. Generation sends relevant Sim details, events or conversations to the service you configure. Footage comes from Chinese-language gameplay. Dialogue varies by save and model.

