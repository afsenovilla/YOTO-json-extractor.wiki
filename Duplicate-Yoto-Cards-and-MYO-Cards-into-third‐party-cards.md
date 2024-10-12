## Table of Contents
- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Step-by-Step Guide](#step-by-Step-guide)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Advanced Info](#advanced-info)
- [Conclusion](#conclusion)

## Introduction
Duplicating Yoto cards onto generic MIFARE Ultralight EV1 cards or other third-party cards can seem complicated, but the process is simpler than many guides suggest. This guide will walk you through the steps required to copy your Yoto content onto third-party cards using nothing more than a phone and a compatible NFC app.

> **Important:** Ensure that your third-party cards are **MIFARE Ultralight EV1 48B** cards. If they are **128B** cards, additional steps are required (see [troubleshooting](#troubleshooting) below).

---

## Prerequisites

- A smartphone with NFC capabilities
- A Yoto player
- A MYO (Make Your Own) Yoto card
- MIFARE Ultralight EV1 48B cards (128B cards require extra formatting)
- An NFC app (recommended: **NXP Tag Writer** or **NFC Tools**)

---

## Step-by-Step Guide

1. Choose the content you want to duplicate using the Yoto App.

2. Press the "Link to a card" button, and scan your MYO card.

3. Insert the MYO card into the Yoto player again to start downloading the content.
- If your content is already downloaded, skip this step.
    - Wait a couple of minutes and leave the content playing for a bit to make sure the download starts.
    - It’s best to wait until the download is complete before proceeding to the next step.
    - You can check if the content is downloaded to your Yoto player through the App.
    - If it's not done yet, leave the Yoto Player on while charging and make sure it's connected to the Internet.

4. Format Your Third-Party NFC Card
- **Using NFC Tools app**
    - Open the NFC Tools app on your phone.
    - Navigate to **Other -> Format memory**.
    - Tap your third-party NFC card to format it.
   
- **Using NXP Tag Writer**
    - Open NXP Tag Writer.
    - Tap “Erase & Format”.
    - Tap your third-party NFC card to format it.

3. Copy the Tag Data
- **Using NFC Tools app**
    - Go to **Other -> Copy tag**.
    - Tap your MYO card.
    - Now tap your formatted third-party card.
   
- **Using NXP Tag Writer**
    - Open the NXP Tag Writer app.
    - Tap **“Click above to read the tag”** and hold the MYO card to your phone.
    - Select **“Write/Edit this content”**.
    - Tap **“Save & Write”**, then place the blank NFC card on your phone to copy the data.

4. Test the Card
- Insert the third-party card into your Yoto player.
- The content should now play from the new card. It will even remember the playback point if you had already started the content.

---

## Troubleshooting

- I hear a beep when I insert the third-party card and the content is not playing on the Yoto Player
    - **Issue:** The third-party card works on your phone but doesn’t play content on the Yoto player.
    - **Solution:** Insert the MYO card into the Yoto player again to start downloading the content. It’s best to wait until the download is complete before proceeding to the next steps. You can check if the content is downloaded to your Yoto player through the App. If it's not done yet, leave the Yoto Player on while charging and make sure it's connected to the Internet.

- 48B vs 128B Cards
    - If you are using 128B MIFARE Ultralight EV1 cards, they must be formatted to 48 bytes using custom commands before copying any Yoto content. You can send these commands using NFC Tools or similar apps.
    - For a fresh, unformatted 128B card, the following commands configure the card to appear as a 48B card to the Yoto player. After running these, you can proceed to copy the tag data as outlined above:

> `A2:03:E1:10:06:00, A2:04:03:04:D8:00, A2:05:00:00:FE:00`

---

## FAQ

- What happens if I rewrite a MYO card I cloned? Will the cloned one stop working?
    - No, the cloned card acts as a copy of a MYO card at the time this was cloned, so you can use that MYO again normally.

- Can I use any NFC cards with Yoto?
    - No, Yoto requires specific cards (MIFARE Ultralight EV1, 48B) to work. Generic NFC cards or those formatted to a larger capacity (like 128B) will not work unless properly configured using the above commands.

- Are Yoto cards write-protected?
    - Official Yoto cards are not write-protected and contain a URL to Yoto services. However, unofficial cards can only load and play content on the phone, but they cannot link to content via the Yoto player.

---

## Advanced Info

- Packet Sniffing and NFC Security
    - Yoto uses encrypted communication with the device via MQTT over a standard IoT setup. While packet sniffing won’t reveal much due to encryption, exploring Yoto’s API and cloud services (likely hosted on AWS) might provide additional insights for advanced users.

- Advanced NFC Command Guide
    - When modifying third-party cards, be aware that MIFARE cards have a one-time programmable block (block 03). Setting bits in this block is irreversible, so careful use of commands is necessary when altering the card's size and structure.

---

## Conclusion
Duplicating Yoto and MYO cards onto generic blank NFC cards is a straightforward process once you have the right tools and understand the formatting requirements. By following this guide, you can create functional third-party cards and expand your Yoto content library with ease.
