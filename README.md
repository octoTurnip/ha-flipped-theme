# HA Flipped Theme for Home Assistant
A **Flip Phone Cover Screen focused** and mobile oriented theme for Home Assistant <br/>
with tweaks that blend some Material 3 and Liquid Glass elements.

<img width="70%" alt="vision-light" src="https://github.com/octoTurnip/ha-flipped-theme/blob/main/assets/HA_Flipped_Preview.gif" />

> [!WARNING]  
> **Current theme is for Home Assistant version 2026.4.4!** <br/>
> I haven't updated yet do to my jobs current recent workload, but rest assured... <br/>
> An updated theme will be released soon.

## Installation

> [!NOTE]
> Currently waiting for HACS (Home Assistant Community Store) approval. <br/>
> You will need to add as a repository until approved.

**Prerequesits:**
- [UIX](https://github.com/Lint-Free-Technology/uix) (the card-mod replacement)
- [HACS](https://hacs.xyz/docs/setup/download)
- The below YAML code to be in your `configuration.yaml` file (reboot required):

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

1. *Press the button below to add my theme as a repository in HACS.*

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=octoTurnip&repository=ha-flipped-theme&category=theme)

2. *Install `HA Flipped Theme`*

3. *Navigate to your Profile page and find the Theme dropdown*

4. *Select one of the following themes:*
    - `HA Flipped` | the default theme
    - `HA Flipped - NO MOD` | to use the theme without UIX modifications

<br/>

> [!TIP]
> **(Optional) Google Sans Flex Font Installation** <br/>
> I recommend using [Google Sans Flex](https://fonts.google.com/specimen/Google+Sans+Flex) font with this theme. It is the open source version of Google's Google/Product Sans fonts, which were previously not available for publc use. If not installed the theme has a priority list of other Material Design fonts like [Figtree](https://fonts.google.com/specimen/Figtree), [Roboto Flex](https://fonts.google.com/specimen/Roboto+Flex), and [Roboto](https://fonts.google.com/specimen/Roboto), which will be used instead.
> 1. Navigate to a dashboard and then click `✎ Edit dashboard` > `⋮ Open dashboard menu` > `Manage resources`.
> 2. Click `+ Add Resource`.
> 3. In the `URL` field enter the url `https://fonts.googleapis.com/css2?family=Google+Sans+Flex:opsz,wght@6..144,1..1000&display=swap`.
> 4. Select `Resource Type` `Stylesheet`.
> 5. Click `Create`.
> 6. Hard refresh (`CTRL` + `F5`) your browser or clear app/browser cache to ensure the new resource loads correctly.

<br/>

## About
I have a Samsung Galaxy Z Flip, and frequently use the Front Cover Screen.

I've always used the [Material You Theme](https://github.com/Nerwyn/material-you-theme) but wasn't user friendly with the Cover Screen and I wanted something different. <br/>
When I switched to the [Vision OS Theme](https://github.com/Nezz/homeassistant-visionos-theme), it was visually beautiful. But wasnt exactly what I was looking for.

I then decided to make my own theme and just kept updating it with new tweeks that I like/found.
Now I wanted to share it with everyone!

I hope you like the style and elements I have changed to make this theme fun and visually appealing!

### Screenshots
Cover Screen: <br/>
<img width="500" alt="vision-light" src="https://github.com/octoTurnip/ha-flipped-theme/blob/main/assets/HAF_Coverscreen_light.jpg" />

Mobile: <br/>
<img width="30%" alt="vision-light" src="https://github.com/octoTurnip/ha-flipped-theme/blob/main/assets/HAF_Mobile_light.jpg" /><img width="30%" alt="vision-dark" src="https://github.com/octoTurnip/ha-flipped-theme/blob/main/assets/HAF_Mobile_dark.jpg" />

Desktop: <br/>
<img width="700" alt="vision-light" src="https://github.com/octoTurnip/ha-flipped-theme/blob/main/assets/HAF_Desktop_light.png" /><img width="700" alt="vision-dark" src="https://github.com/octoTurnip/ha-flipped-theme/blob/main/assets/HAF_Desktop_dark.png" />

### Overview
My theme starts with a base file from [Material You Theme](https://github.com/Nerwyn/material-you-theme/blob/main/src/material_you.yaml), <br/>
then adds styles and ideas from Apples Liquid Glass UI. 

A popular theme, [Vision OS Theme](https://github.com/Nezz/homeassistant-visionos-theme) has already added many elements from LG into their theme. <br/>
That made it easier to make mine!

**What sets mine appart** is by combining them together (I refuse to use the term "frosted glass"), then adding new elements to it!

- the Front Cover Screen hides the header but leaves room at the bottom for a navigation bar
- cards and pop-ups are a Material 3 tinted "sheet"
- the header is Material 3 based but made it more into a top FAB
- custom background that is displayed EVERYWHERE (Settings, Profile, Intergrations, Automations, etc.)
- sliders and switches are styled after Apples UI
- the sidebar more resembles Apples, but is still a tinted "sheet"
- modified [Bubble card]() to adhear to theme standards & add visual clairity
- ...and many many more!

## Addons & Custom User Options!

Here you can find ways to modify parts of this theme without having to modify the theme.yaml (and re-entering that change with every update). <br/>
Some options make use of a helper entity, allowing you to toggle specific options on or off wenever you like.

> [!NOTE]
> If you would like to see more options added <br/>
> create an issue and set the tag to `add option`. <br/>
> Please add the path to the element if you know it!

### Change the background picture(s)

This theme uses a different photo for both **light** and **dark** mode. <br/>
To change them to your own custom pictures, you will need upload them to your Home Assistant and change their names.
  1. Using the method of your choice *(I use the Filebrowser addon)*, make a new folder in your `/config/www` folder called `ha-flipped`.
  2. Upload your photos to this new folder.
      > It is **not** mandatory to change both photos. <br/>
      > If you only change the light mode photo, in dark mode the backround will still be the default [ha](https://github.com/octoTurnip/ha-flipped-theme/blob/main/assets/backgrounds/ha_flipped_dark.png). <br/>
      > It is also recommended to save these pictures in `.png` format.
  3. Rename the file(s):
      - Name for the __Light Mode__ picture -> `ha_flipped_light`
      - Name for the __Dark Mode__ picture -> `ha_flipped_dark`
  4. Refresh the page or restart the mobile app (sometimes you might have to clear the cashe) and you should see your custom photo now.

### Hide the header

If you dont want the header to be enabled or seen at all, you can create a helper to hide it with help from this theme!
  1. open settings
  2. click on `Devices & services`
  3. then `Helpers` on the bottom
  4. click `+ Create helper`
  5. find and select `Toggle` helper
  6. for the name, copy and paste the following: `ha_flipped_navbar`

  Your options are: `on` = Show the header, `off` = Don't show the header.

### Hide the sidebar

This is useful for a more "Kiosk" style feel.
  1. open settings <br/>
  2. click on `Devices & services` <br/>
  3. then `Helpers` on the bottom <br/>
  4. click `+ Create helper` <br/>
  5. find and select `Toggle` helper <br/>
  6. for the name, copy and paste the following: `ha_flipped_sidebar`

  Your options are: `on` = Show the sidebar, `off` = Don't show the sidebar.

# Shoutouts:

- [Material You Theme v5.0.10](https://github.com/Nerwyn/material-you-theme) for providing the base theme file!
- [Vision OS Theme v3.0](https://github.com/Nezz/homeassistant-visionos-theme) for having helpful fixes to a "Liquid Glass" style UI.
- Home Assistant (of course) the BEST and ONLY Smarthome you need <3
- [Mariusthvdb gist 2026.2.21](https://gist.github.com/Mariusthvdb) for providing vars I was unaware of.
