# Gmail Webapp (unofficial)

Gmail in its own window on Debian-based Linux, with a rainbow theme button.
This project is not made or endorsed by Google.

## Features

- Own window and app menu entry, no browser needed
- **Customize UI** button: Red, Orange, Yellow, Green, Blue, Indigo, Violet, Cycle rainbow and Default
- Remembers your login and theme
- Links to other websites open in your normal browser
- Attachments save to your Downloads folder

## Requirements

- A Debian-based distro, such as Debian or Ubuntu
- Internet connection
- Python 3, GTK 3 and WebKitGTK (`apt` installs these for you)

## Install

From the folder containing the file:

```bash
sudo apt install ./gmail-webapp_3.0_all.deb
```

Then open **Gmail** from your app menu, or run `gmail-webapp`.

## Uninstall

```bash
sudo apt remove gmail-webapp
```

To also delete your saved login and theme, close the app and run:

```bash
rm -rf ~/.local/share/gmail-webapp ~/.cache/gmail-webapp
```

## Known limitations

- Google may block sign-in with "This browser or app may not be secure".
- The theme is a color tint over the whole page, so it also tints photos and images. Pick **Default** to see true colors.
- Loading and signing in to Gmail have not been tested.
