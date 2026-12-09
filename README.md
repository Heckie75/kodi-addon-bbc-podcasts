# BBC Podcasts

Kodi audio add-on for listening to podcasts by the BBC.

## Description

### English

Podcasts by BBC in KODI. All contents are streamed from https://www.bbc.co.uk/podcasts

### Deutsch

Kodi Addon für Podcasts der BBC. Alle Inhalte werden gestreamt von https://www.bbc.co.uk/podcasts

## Requirements

- `xbmc.python` 3.0.0
- `script.module.requests` 2.25.1
- `script.module.beautifulsoup4` 4.6.2
- `script.module.xmltodict` 0.12.0+matrix.2

## Disclaimer

### English

The author of this addon is not responsible for the contents which are streamed to this device. Especially the user of this addon is in responsibility to convince that copyrights and right of use are not violated. All contents are streamed from https://www.bbc.co.uk/podcasts

### Deutsch

"Der Author des Addons ist nicht verantwortlich für die Inhalte, die auf Ihr Gerät gestreamt werden. Insbesondere liegt es in der alleinigen Verantwortung und Pflicht des Addon-Nutzers sich davon zu überzeugen, dass die Urheberrechts- und Nutzungsvereinbarungen der zum Streaming aufgerufenden Websites und Inhalte nicht verletzt werden. Alle Inhalte stammen von https://www.bbc.co.uk/podcasts"

## Assets

- Icon: `plugin.audio.bbcpodcasts/resources/assets/icon.png`
- Fanart: `plugin.audio.bbcpodcasts/resources/assets/fanart.png`
- Screenshots:
  - `plugin.audio.bbcpodcasts/resources/assets/screenshot_1.png`
  - `plugin.audio.bbcpodcasts/resources/assets/screenshot_2.png`
  - `plugin.audio.bbcpodcasts/resources/assets/screenshot_3.png`

## Version History

### 2.0.8 (2026-12-06)

- Fixed Podcasts We Love and All-Time Favourites menu parsing
- Fixed BBC API pagination and malformed API items
- Added 50-item pagination with previous/next controls
- Removed All Podcasts menu
- Restored uncertainty markers for entries with unavailable download URLs
- Added a setting to hide or display uncertain entries marked with `˟`
- Added help text for the uncertain entries setting

### 2.0.7 (2024-02-21)

- Minor bugfix

### 2.0.6 (2024-02-10)

- Changed parser after changes on the website, i.e. switched to the API

### 2.0.5 (2023-11-15)

- Changed parser after changes on the website, i.e. fixed paging

### 2.0.4 (2023-02-02)

- Improved thumbnail if an item is added to favourites

### 2.0.3 (2022-06-02)

- Changed parser after changes on the website, i.e. fixed paging of all podcasts
- Improved performance when loading RSS feeds with episodes

### 2.0.2 (2022-01-31)

- Changed parser after changes on the website

### 2.0.1 (2021-09-12)

- Fixed exception that prevented the All Podcasts menu from working because of a `NoneType`

### 2.0.0 (2021-08-14)

- Changes after the relaunch of the BBC Podcasts website

### 1.0.1 (2021-08-01)

- Migrated to the new settings format

### 1.0.0 (2021-05-24)

- Initial version
