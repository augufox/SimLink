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

## 2. Social Feed

Sims post about things that happen to them, stories in the papers, and people in their social circle. They can address someone indirectly or share their interests and routines. Post, like, comment or reply from the phone or the Agent. Automatic posts, likes and comments for your active Sims have separate controls.

<img src="media/moments-en.png" alt="Social posts and replies translated inside the screenshot" width="928">

## 3. Messages

Switch between active Sims to browse their contacts and send texts on the phone or in the Agent. Replies can draw on the recipient’s personality, relationships, location, activity, mood and recent chats. Contacts can also message you first. Send money from household funds, receive holiday gifts, respond to a confession or invite someone over or out to a venue. The other Sim needs to agree and the game must allow the visit. You can accept, decline or ask for time to consider a confession.

<img src="media/sms-full-en.png" alt="The contact list and a full chat view, shown in English" width="868">

<img src="media/gift-received-en.png" alt="Incoming holiday gift" width="390">

<img src="media/send-en.png" alt="Outgoing transfer and reply" width="520">

<img src="media/confess-en.png" alt="Confession and reply" width="500">

<img src="media/visit-confirmed-en.png" alt="Invitation followed by its in-game confirmation" width="560">

## 4. Live Chat

Install the Live Chat add-on to choose how conversations play out. Write each turn yourself, let the Sims continue automatically, give them a topic, or select Casual Chat to let them open on their own. Conversation bubbles appear in the game. The Agent keeps a history by location and lets you adjust how often autonomous chats happen.

![Lali and Dixie talk about Lali’s father, with English text in their conversation bubbles](media/father-en.gif)

## 5. Mind Reading and Inner Thoughts

Install the Mind Reading add-on and select a Sim to see what’s on their mind. Enable automatic thoughts to get occasional glimpses prompted by what’s happening in the game. The Agent can search the history by Sim.

![English text inside Dixie’s thought notification](media/thought-en.png)

<img src="media/writing-scene-en.jpg" alt="A Sim writing at her laptop" width="920">

<img src="media/dream-scene-en.jpg" alt="A sleeping Sim and her dream" width="920">

## 6. Heart Signal

Filter residents by trait, age, gender and relationship status, and browse one-way and mutual matches. Profiles show relationship status, work, interests, traits and compatibility scores. Send a friend request from the profile to unlock calling and invitations once you become friends. Search and compatibility scores are calculated in the game without an AI call.

<img src="media/profile-full-en.png" alt="Full profile before adding a friend" width="440">

<img src="media/heart-after-en.png" alt="Profile actions after becoming friends" width="440">

## 7. Event Log

SimLink records supported events from the base game, including career changes, promotions and relationship milestones. The core package with NRaas support also imports stories from NRaas StoryProgression. In the Agent, pick a town day, search by Sim, event or location, and select a row to read its details. These records provide material for the newspapers and Town Stories.

![Day 125 in the Event Log with preview English labels](media/event-log-en.png)

## 8. Town Stories

Choose a date range, a lead Sim or household, supporting characters, a style and length in the Agent. Add a prompt to guide the story. It can draw on town events, relationships, the lead Sim’s message memories and their social posts. Stories are saved with the current save and can be exported as TXT or Markdown.

## Installation

Folder and button names below use provisional English translations.

1. Close the game and Agent, back up your save and extract the [v3.0 ZIP](https://github.com/augufox/SimLink/releases/download/v3.0/SimLink_v3.0.zip).
2. From the prerequisites folder, put `SimLinkIO.package` in your Sims 3 user folder under `Mods\Packages`. Put `SimLinkIO.asi` in the game installation’s `Game\Bin`, next to `TS3W.exe` or `TS3.exe`. Skip the optional `ddraw.dll` if you already have a working ASI loader.
3. From the mod folder, choose **one** core package. Use `SimLink.package` with NRaas StoryProgression or `SimLink_WithoutNRaas.package` without it. Place it in `Mods\Packages`. Add any of the three optional packages from the Optional Add-ons folder there too.
4. If upgrading, replace the old Agent and installed SimLink packages. Remove `00_SimLink_PathProvider.package`. Other mods may still need Battery Utility or S3SE. Delete `scriptCache.package` from your Sims 3 user folder after manual installation. If you use Tiny UI Fix, regenerate its patch.
5. Run `02_Agent\SimLink.exe`. Under **Settings → API Settings**, enter your API key, base URL and model. Select **Test Connection** to test, save, then **Start Backend** to start the background service. Leave it running while you play.
6. Load your save and select **Check Phone** on your Sim’s phone. Use **Detect Latest Save** in the Agent if you need to check which save is active.

Install v3.0 manually the first time. The Agent checks for updates at startup. When the download icon beside the version turns green, close the game, stop the background service and click the icon to choose components.

**Free to share. Please don’t resell SimLink.** Your AI provider may charge for usage. Generation sends relevant Sim details, events or conversations to the service you configure. Footage comes from Chinese-language gameplay. Dialogue varies by save and model.

