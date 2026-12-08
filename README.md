# 🎲 SK FaceCam Gacha

### Your facecam. Your rotation. Your rules.

A randomized image and GIF rotation system for OBS, powered by Streamer.bot.

---

## 📸 What is FaceCam Gacha?

Not every streamer wants their actual camera on screen all the time.

Sometimes you want to step away from the camera, keep your face off-screen, or simply switch things up without losing that personal connection with your chat.

That's where **SK FaceCam Gacha** comes in.

Originally created as an alternative to displaying a traditional facecam, FaceCam Gacha allows streamers to rotate between different images and GIFs to keep their on-screen presence fresh, entertaining, and interactive.

Viewers can redeem channel points or activate a custom trigger to randomly select an image or GIF from a configured collection.

The name *FaceCam Gacha* comes from its original purpose: using randomized images as an alternative to your facecam rather than simply functioning as an image randomizer.

Whether you're taking a break from the camera, using funny reaction images, showcasing community favorites, or giving chat something new to interact with, the choice is yours.

**Your stream, your rotation.**

## ✨ Features

- 🎲 **Randomized Selection:** Randomly selects GIFs and images from your configured source pool.
- 🎁 **Channel Point Integration:** Connects directly to Twitch channel point rewards.
- 🔌 **Custom Trigger Support:** Adaptable to Kick and other platforms through custom triggers.
- 🎥 **OBS Integration:** Automatically manages source visibility.
- 🖼️ **Manual Selection Support:** Recognizes manually activated images and GIFs.
- 🔄 **Anti-Repeat Logic:** Avoids immediately selecting the previously displayed source when alternatives are available.
- 📂 **Separate Source Lists:** Configure eligible and excluded sources independently.
- 🎛️ **Stream Deck Compatibility:** Trigger and manage selections through external controls.
- 💾 **Persistent Tracking:** Uses Streamer.bot global variables to track previous selections.

## 🛠️ Requirements

Before getting started, make sure you have:

- [OBS Studio](https://obsproject.com/)
- [Streamer.bot](https://streamer.bot/)
- Configured OBS image or media sources.
- A connected Twitch or Kick integration, depending on your setup.

## 📥 Installation

1. Download the SK FaceCam Gacha Streamer.bot export file from this repository.
2. Open Streamer.bot.
3. Import the downloaded action file.
4. Locate the imported **FaceCam Gacha** action.
5. Open the **C# Execute Code** subaction.
6. Customize the OBS scene name and source lists to match your setup.
7. Save your changes.
8. Connect the action to your Twitch channel point reward or preferred custom trigger.

Once configured, you're ready to let the Gacha do its thing.

## ⚙️ Configuration

### OBS Scene

Set the scene variable to the name of the OBS scene containing your GIF and image sources.

Make sure the scene name matches the name used in OBS.

### Eligible Sources

Add every OBS source you want included in the randomized selection pool.

These are the images and GIFs that viewers can potentially activate through the Gacha.

### Excluded Sources

Add any sources that should never be included in the randomized selection pool but should still be hidden when the Gacha is redeemed.

### Important

**OBS scene and source names must match exactly.**

Capitalization, spacing, and spelling matter.

## 🎛️ Manual Selection

FaceCam Gacha also supports manually changing your displayed image or GIF through Stream Deck or another OBS control.

When a redemption occurs, the script checks which eligible source is currently visible. This allows it to recognize manual selections and avoid immediately selecting the same source again.

For the best experience, configure your manual controls to hide the previously displayed source whenever activating a new one.

This keeps the rotation consistent whether the image was selected manually or through chat.

## 🔄 How It Works

Here's what happens behind the scenes when someone activates the Gacha:

1. A viewer redeems the configured channel point reward or activates a custom trigger.
2. Streamer.bot checks the currently visible eligible source.
3. The previous selection is removed from the available rotation when alternatives exist.
4. A random eligible source is selected.
5. Other eligible sources are hidden.
6. The newly selected source is activated in OBS.
7. Excluded sources are hidden.
8. The latest selection is saved using a Streamer.bot global variable.

The result is a randomized rotation that stays consistent with your OBS setup while giving viewers a little control over what appears on stream.

## 🧩 Customization

FaceCam Gacha is designed to be adaptable to your own streaming setup.

You can customize:

- OBS scene name.
- Eligible source list.
- Excluded source list.
- Streamer.bot global variable.
- Channel point reward or custom trigger.

You can add or remove sources without having to rewrite the main selection logic.

## 👨🏾‍💻 About the Creator

**Developed by WhoTfSK (Supreme Kai)**

WhoTfSK is a New York City-based creator, technology enthusiast, and gamer combining hands-on IT experience with gaming, streaming technology, and community-driven entertainment.

From OBS configurations and streaming tools to gaming and technology discussions, the goal is to make useful technology accessible while creating a space where gaming and culture meet.

### 🌐 Follow the Journey

Catch the streams, see the tools in action, and join the community.

- **Twitch:** [twitch.tv/WhoTfSK](https://twitch.tv/WhoTfSK)
- **Ko-fi:** [Support the project](https://ko-fi.com/R5V72C10HL)
- **Cash App:** [Cash App](https://cash.app/$xdSupremeKai)]

Come through for gaming, technology, music, and conversations with my community **The Ave**.

## 🤝 Support & Contributions

Found a bug, have an improvement, or want to contribute?

Feel free to open an issue or submit a pull request.

If you find this project useful:

- ⭐ Give the repository a star.
- 🗣️ Share it with other creators.
- 🛠️ Contribute improvements and suggestions.

Every bit of support helps keep projects like this moving forward.

## 📄 License

Released under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

---

<sub>Built by WhoTfSK in NYC. Stay unpredictably creative.🗽</sub>
