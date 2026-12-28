<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/c7a7108d-21f0-44b0-b073-cd857ae15842">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/41b2b033-5c89-44b4-9e26-5cf755efbd9c">
  <img alt="Logo" src="https://github.com/user-attachments/assets/41b2b033-5c89-44b4-9e26-5cf755efbd9c">
</picture>

## Intro
I recently discovered the joy of [userChrome.css]([https://support.mozilla.org/en-US/kb/contributors-guide-firefox-advanced-customization](https://docs.zen-browser.app/guides/live-editing)) in Firefox: it's a CSS stylesheet that applies to the browser's UI elements instead of whatever website you're looking at. Very nifty!

I use Zen Browser, so after playing around with the styling for a minute I ended up on a result I'm pretty happy with. I hope you like it too!

## Installation
If this ever gets published as a Zen Mod, I'll add a link to that here for easy installation. For now, here's how to install the theme:

1. Open `about:config` in Zen, search for `toolkit.legacyUserProfileCustomizations.stylesheets`, and set it to `true`
    1. I also like to set `zen.view.grey-out-inactive-windows` to false so the window is transparent even if it isn't on top
3. Open `about:support` in Zen, find the "Profile Folder" section and click on "Show in Finder" or "Show in Explorer". A folder should open
4. In that folder, create another folder named `chrome` if it doesn't already exist
5. Download `userChrome.css` and `userContent.css` from here and drag them into the `chrome` folder you just created
6. Restart Zen Browser and enjoy!
