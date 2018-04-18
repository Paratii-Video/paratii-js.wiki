![](https://i.imgur.com/I68Crkb.png)

### 👋 Welcome to the paratii-js wiki!

Below are some simple ideas for hacks:

#### 1. Youtube Exodus

The goal is to create some code to download a video from youtube and upload it to Paratii.
- A web-based interface where you can paste a link of a YT video, get boxes to edit metadata if you will, or just go with straightforward mirroring, and get a link for this video on Paratii.
- _nice extra would be_: to be able to paste the link of a channel, and get all (up to 5) video links by mail to you after the work is done.
- _bonus points for_: have a 2nd step that makes you create an account right there, so you don't have to go to the portal afterwards and secure your keystore.
- _bonus points for_: doing the same with vimeo

**Hint:** After you have downloaded the `.mp4` file from youtube, you can use `paratii.vids.uploadAndTrancode(filePath)` to get the transcoded file, and `paratii.vids.create({ ipfsHash: hashOfTranscodedFile, title: 'Title from youtube'}) to register the file in paratii. This will return an `id`, which you can play on `https://portal.paratii.video/play/{:id}`

* https://docs.paratii.video/ParatiiCoreVids.html#uploadAndTranscode__anchor
* https://docs.paratii.video/ParatiiCoreVids.html#create__anchor

#### 2. Anti-FOMO Telegram (?) Bot

A bot hooked to a server with a Paratii index that notifies you whenever a video you point to has passed 10, 100, 1000 views, and so forth.

#### 3. Youtube Mirror Bot

A chat-based bot that gets a YT link, gives you back a Paratii link, and allows you to directly send this link to contacts (in your FB or Telegram friend list).

**hint:** use `paratii.vids.get(videoId)` to get information about the video, including its views.

* https://docs.paratii.video/ParatiiCoreVids.html#get__anchor

#### 4. "Donate widget" for the player

Create a "donate" widget for our player 

**hint:**  use `paratii.eth.transfer()` function for transferring PTI or ETH

#### 5. Easy "record your desktop and save"

Maybe a desktop or mobile app you just (1) double click the icon; get a play / pause button; record something you do; go back to the icon, pause; simple quicktime-style video trimming; push "upload"; the app stays loading (does all the loop); give you a playable URL for the video on the portal.

### 📲 With Toshi
_There's under [30 dApps in Toshi as for March-April 2018](https://blog.toshi.org/presenting-the-all-new-toshi-%C3%B0app-browsing-experience-566c6d01dce4). One can build a JS bot on top of their SDK and piggyback on an "out-of-the-box" Ethereum (Parity) backend. See ["SOFA" protocol](https://www.sofaprotocol.org)._

#### 6. Make the Paratii player playable inside Toshi with WebView
See: https://developers.toshi.org/docs/webview-dapps#section-linking-to-webview-from-a-toshi-app-chat

#### 7. Toshi Paratii recommender
Make a bot that can be asked for recommendations; asks back which kind of recommendation; gets the input and matches it with **tags** (requires functional tags) on the Paratii index; offers a recommendation or two with their links.

#### 8. Toshi Tipping Bot
Assuming we have a playable player in Toshi, one could make a bot for directly tipping the identity associated with the owner of a given video. I install the bot, and then, whenever I see a Paratii video in Toshi, I can say @bot tip this video with 0.01 ETH, and the bot will get my money, -make an escrow account for the guy on the other side, and then... wouldn't be able to send the money 'cause the destinatary address is in our testnet. Would it be possible to (1) have us in the middle sending a notification to this guy somehow (portal or email) and asking him to register in Toshi and create a wallet and somehow prove he's the original owner (signing something to the bot with the original pv key - can be very tricky w/ desktop vs. mobile), so he can claim his money in the app?- *your testnet address will also work on the main net*

#### 9. Toshi Poolstaker
A bot through which I can pick a video, send a link of it to multiple contacts (the bot does the sending), and then the guys can respond to the bot if they want to stake on that video with me (give it a leap of faith, a bet, a pump, however you name it). The "friends" move funds from their wallet into the bot's wallet, which also gets funds from the original "video sender", and stakes all together, through his address, on the video. The idea is that it'd be able to redistribute earnings periodically, through Toshi (bot collects and does the divisions), or by creating a Paratii account for each user, sending them somehow, and telling them to secure it.
(At our current state, this would be very theoretical and wouldn't work the full loop, but could make for an interesting demo. Presumes staking and **unstaking** are present in the lib, at least).

### 💭 Less specific

#### 10. Make an alternative interface for challenging in the propose-challeng mechanism
Bot-based? Some subtle UI? Voice commands (https://github.com/clappr/clappr-speech-control-plugin)? A web-interface just for this? 

#### 11. Decentralized object detection on videos
A way for watching new videos registered on chain and searching for patterns in order to aggregate them in tags/lists.

#### 12. Network visualiser
Create a (simple) network visualizer for our ipfs network (showing peers, download speeds, etc). 
Ideally this is a widget that we can integrate in the player (may be something standalone too). You can use the IPFS library here, which is avaiable at `paratii.ipfs.start()` [need to document this]


### ... more ideas....

