# The Neighbourhood Flock (phone version)

Recent eBird sightings drawn as a collage of illustrated birds, laid out for a phone and with a **Near me** button so it can be used while out walking.

**Live page:** <https://wendy74ca.github.io/Flockphone/>

See also the [computer version](https://wendy74ca.github.io/BirdApp/) and the [iPad version](https://wendy74ca.github.io/BirdAppiPad/).

## What it does

- **Near me** shows birds reported within 1, 2, 5, 10 or 25 km of where you are, and each bird's details say how far away it was reported. It works anywhere eBird has reports. The page tries Near me when it first opens and remembers your choice. Tap the button again to switch back to the place menus.
- **Tap** a bird for its details. A blue **Hear** button and an **I saw this** button stack below them at the bottom of the screen. **Press and hold** a bird to open its eBird page. **Pinch** to zoom.
- The place menus cover Richmond and Nelson, BC and Southern Alberta, including a list of Richmond birding spots.
- A soft blue glow marks birds that are new to the area: reported yesterday or today, with no earlier report in the time window you chose.
- **Find a bird** shows where a bird has been reported in the last 30 days in a region.
- **My list** keeps your own record of sightings with a date, place and, from Near me, an exact position. You can edit, search, sort and filter it by year or place, print it, back it up, and **export it in eBird's import format** to upload to your eBird account.
- The credits show for 5 seconds, then shrink to a small Credits link.

## Allowing your location on an iPhone

1. Open **Settings**, then **Privacy & Security**, then **Location Services**, and make sure it is on.
2. Scroll to **Safari Websites** and choose **While Using the App**.
3. In Safari, tap **aA** in the address bar, then **Website Settings**, and set **Location** to **Allow**.
4. Reload the page and tap **Near me**.

Tip: in Safari, use Share, then Add to Home Screen, to open it full screen like an app. A Home Screen copy can keep its own saved keys and list, separate from Safari.

## Getting started

The page needs a free **eBird API key** to load sightings. A free **Xeno-canto API key** is only needed if you want to hear bird calls.

- eBird key: sign in at [ebird.org](https://ebird.org), then request a key at <https://ebird.org/api/keygen>.
- Xeno-canto key: create a free account at [xeno-canto.org](https://xeno-canto.org) and copy the key shown on your account page.

The page asks for each key the first time it needs it and remembers it in your browser. Use your own keys and please don't share them.

## Privacy

There is no server and no account. Your keys, your list and your settings are stored only in your own browser (local storage) on your own device. The page talks directly to eBird and Xeno-canto, and, if you use Near me, reads your device's location only to ask eBird for nearby sightings and to save it with sightings you log.

## Updating

To update the live page, replace the file in this repository and commit. Browsers keep the saved keys and list, because the web address does not change.

## Credits and licence

- **Concept and many drawings:** inspired by [Avian Visitors](https://theodore.net/projects/AvianVisitors/) by Teddy Warner, whose bird drawings are used under CC BY-NC-SA 4.0.
- **More drawings:** community sets by SupraBitKid, RoqueAlonso and theskyisthelimit (CC BY-NC-SA 4.0), plus some drawings generated with Gemini and curated by the page's owner.
- **Sightings:** [eBird](https://ebird.org), Cornell Lab of Ornithology, through the eBird API.
- **Bird calls:** [Xeno-canto](https://xeno-canto.org). Recordings are streamed from Xeno-canto, not stored here, and each recordist and licence is shown when a call plays.

This project is released under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International licence (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/). You may share and adapt it for non-commercial use, with credit, and you must share your changes under the same licence.

This is an independent project. It is not affiliated with or endorsed by eBird, the Cornell Lab of Ornithology, Xeno-canto or Teddy Warner.
