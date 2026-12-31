[Chinese](README.md) | **English**

![English translation and language-specific adjustments are still in progress.](media/translation.png)

# SimLink for The Sims 3

> “Got a minute? Come over to my place. I’ll give you the shell.”

Cody’s been asking about the seashells you collected. You suggest meeting at the park, but she’s tied up at art club. By the time you ask again, she’s already in bed. What if you change the invitation?

> **Cody** · “Did you find anything pretty and rare?”  
> **You** · “I did! Are you free? I’ll bring it to the park.”  
> **Cody** · “I can’t get away from art club right now.”  
> **Later** · “I’m home and I’m not moving. Hang on to it for me!”

![Two conversations about meeting at the park](media/invite.png)

*Fig. 1 · Two attempts to deliver one seashell.*

> **Game notification** · “Cody has agreed to come over.”

![The game confirms that Cody is coming over](media/visit.png)

*Fig. 2 · A change of venue does the trick.*

SimLink brings the everyday life of your save into texts, newspapers and stories. The in-game mod records what happens around town. A Windows desktop companion, the Agent, connects to the AI service you choose. Sims can draw on their personalities, relationships, current circumstances and earlier conversations when they reply.

[Download v3.0 for Windows](https://github.com/augufox/SimLink/releases/download/v3.0/SimLink_v3.0.zip) · [Installation](#installation) · [Release notes](https://github.com/augufox/SimLink/releases/tag/v3.0)

## Messages · 模信

Text a Sim you know from your phone or the Agent. They might write first, or be too busy to reply. Invite them over, suggest a meeting place or ask them on a date. If they agree and the game allows it, they can actually head out to meet you.

Friends can send holiday gifts. Someone might even ask you to go steady. Say yes, turn them down or ask for time to think. To send a gift from household funds, type `/转账 500 Happy holidays!` in the in-game chat.

| A holiday gift | A confession from the butler |
| --- | --- |
| “I’m done with him for good this time. … Spring’s here, handsome. Go have a drink on me.” | “Somewhere along the way, you became more than my employer or an old friend. Would you go steady with me?” — “We have no future together.” — “All right. I understand. … I’ve still got the house to tidy.” |
| ![A red envelope worth 420 Simoleons](media/gift.png) | ![The butler asks to go steady and gets turned down](media/letter.png) |
| *Fig. 3 · A breakup and a §420 gift in the same conversation.* | *Fig. 4 · Back to the chores after a difficult question.* |

## Moments · 朋友圈

Post a thought, leave a like or reply to a particular comment. Sims post about town events and the little things on their minds. You decide whether your active Sims can post, like or comment on their own.

> **Post** · “New rule! From now on, anyone who eats with me has to offer me a bite of something good. I have a perfectly good reason.”  
> **Replies** · “Well, congratulations!” · “What’s the good news? Just say what you’re craving!” · “Fine, take all the meat on my plate. Now spill!”

![A food-related announcement and three comments](media/moments.png)

*Fig. 5 · Friends have a few theories about the new dinner rule.*

## Town newspapers · 城镇日报

The same day looks different depending on whose paper you pick up. Read all four on your phone, or open the Agent to browse past issues, generate an edition for a specific day or export it. Each paper has its own editable voice.

| Top left · Today’s Brief | Top right · Community Watch |
| --- | --- |
| A writer gets a promotion just as her relationship ends. A local teen starts high school. | A move to a better home raises a question for the neighborhood. How do you keep old friendships alive when everyone moves away? |
| **Bottom left · Gossip Central** | **Bottom right · Over Tea** |
| A business figure and a rising journalist quietly get together while a writer and her partner split. | A retired musician crosses town to visit his daughter. After a big week at work, a meal with Dad might be just what she needs. |

![A four-panel spread of the local newspapers](media/press.png)

*Fig. 6 · Issue 100 of all four papers, in the order shown above.*

## Town Stories · 小镇故事

Where would you start a short story about that writer? With the promotion, or with her father knocking at the door?

Choose a Sim or household, a date range and a supporting cast in the Agent. Pick a style and length, decide how freely to adapt events, then add a writing prompt. Stories can draw on relationships, events, the lead Sim’s message history and their own posts. Stories are saved with the current save’s data and can be exported as TXT or Markdown.

## Optional features

### Live Chat · 实时对话

Click another Sim and choose **随便聊聊** to let them break the ice. Choose **实时对话（SimLink）** to write your own lines, give them a topic or let them keep talking. In the Agent you can revisit conversations by location and set how often Sims strike up conversations on their own.

![Lali and Dixie argue, with timed English subtitles above the original Chinese dialogue](media/chat-en.gif)

*Fig. 7 · Lali needs some time alone. Unfortunately, she opens with “You’re kind of annoying.”*

### Mind Reading and Inner Thoughts · 读心术与自动心声

Click a Sim and choose **读心术** to see what’s on their mind. Turn on automatic thoughts to get occasional glimpses throughout the day. Search the history by Sim in the Agent.

> **Dixie** · “Lali always makes such a fuss when she tells these stories. It’s not scary at all. The plot’s so fake… But she’s having so much fun. I’ll let her carry on.”

![Dixie listening to a ghost story while privately critiquing the plot](media/thought.jpg)

*Fig. 8 · A decidedly unimpressed audience of one.*

### Heart Signal · 心动信号

Find residents by trait, age, gender and relationship status. Open a profile to send a friend request. The game calculates matches locally, without an AI call.

> **Left** · Choose up to five traits, select gender and age, and optionally tick “Singles only.”  
> **Right** · Switch between “Who I like,” “Who likes me” and “Best matches.” The last tab shows mutual compatibility.

![The search filters and three ranked matches](media/heart.png)

*Fig. 9 · Search by preference or check for mutual interest.*

## Installation

1. Close the game and Agent, back up your save and extract the [v3.0 ZIP](https://github.com/augufox/SimLink/releases/download/v3.0/SimLink_v3.0.zip).
2. In `00_前置文件`, put `SimLinkIO.package` in your Sims 3 user folder under `Mods\Packages`. Put `SimLinkIO.asi` in the game installation’s `Game\Bin`, next to `TS3W.exe` or `TS3.exe`. Skip the optional `ddraw.dll` if you already have a working ASI loader.
3. In `01_Mod`, choose **one** core package. Use `SimLink.package` with NRaas StoryProgression or `SimLink_WithoutNRaas.package` without it. Place it in `Mods\Packages`. Add any of the three optional packages from `02_选装` there too.
4. If upgrading, replace the old Agent and installed SimLink packages. Remove `00_SimLink_PathProvider.package`. Other mods may still need Battery Utility or S3SE. Delete `scriptCache.package` from your Sims 3 user folder after manual installation. If you use Tiny UI Fix, regenerate its patch.
5. Run `02_Agent\SimLink.exe`. Under **设置 → API 设置**, enter your API key, base URL and model. Select **测试连接** to test, save, then **启动后台运行** to start the background service. Leave it running while you play.
6. Load your save and select **查看手机** on your Sim’s phone. Use **检测最新存档** in the Agent if you need to check which save is active.

Install v3.0 manually the first time. The Agent checks for updates at startup. When the download icon beside the version turns green, close the game, stop the background service and click the icon to choose components.

**Free to share. Please don’t resell SimLink.** Your AI provider may charge for usage. Generation sends relevant Sim details, events or conversations to the service you configure. Footage comes from Chinese-language gameplay. Dialogue varies by save and model.

