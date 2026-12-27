# Music Inventory

Keep track of your records, CDs and tapes in a single web page that runs on your own computer. There is nothing to install, no account and no server.

![1970s dashboard](screenshots/dashboard-1970s.png)

## Features

- **Dashboard** with totals by type and decade, most collected artists, recent additions, and counts of missing details
- **Inventory** with artist, album, type, release year, pressing year, condition, record label and catalog number
- **Search, filter and sort**, including searches that ignore accents
- **Pick something to play** for when you can't decide
- **Excel import** from a template, with a preview before anything is added
- **Reports** as PDF, Excel or Word
- **Lookup** of release year and record label from [MusicBrainz](https://musicbrainz.org)
- **Five layouts** inspired by the rock and pop culture of the 60s, 70s, 80s, 90s and 2000s

| 1960s | 1980s |
| --- | --- |
| ![1960s layout](screenshots/dashboard-1960s.png) | ![1980s layout](screenshots/dashboard-1980s.png) |
| **1990s** | **2000s** |
| ![1990s layout](screenshots/dashboard-1990s.png) | ![2000s layout](screenshots/dashboard-2000s.png) |

![Inventory page](screenshots/inventory-1970s.png)

## Get started

1. Download this project: click **Code**, then **Download ZIP**, and unzip it.
2. Open `Music Inventory.html` in Chrome or Edge.
3. On the **Inventory** page, add a title, use **Initial import**, or click **Load samples** to look around first.
4. On the **Dashboard**, under **Keep your data**, click **Create data file** and save it in the same folder as the app.

Do step 4 before you enter much. Without a data file, your inventory lives only in that browser, and clearing browser data would erase it.

## Your data

- Your inventory is saved in your browser and, once you create it, in `music-inventory-data.json`.
- When the data file sits next to the app, it loads by itself each time you open the app.
- Your browser asks for permission to save the first time you change something after reopening the app. Browsers require this for pages opened from disk.
- To move to another computer, copy the whole folder. You choose the data file once on the new computer before it can save there.
- Each folder keeps its own inventory, so you can run separate copies side by side.
- **Download backup** and **Restore backup** work in every browser.

## Import from Excel

Fill in `Music Inventory Import Template.xlsx`, then choose **Initial import** on the Inventory page.

| Column | Required | Notes |
| --- | --- | --- |
| Artist | Yes | |
| Album | Yes | |
| Type | Yes | Record, CD or Tape |
| Release year | No | When the album first came out. The decade chart uses this. |
| Pressing year | No | When your copy was made. Mainly for records. |
| Condition | No | Mint, Near mint, Very good plus, Very good, Good, Fair or Poor |
| Record label | No | |
| Catalog number | No | Leading zeros are kept |

You can import the same file again. Titles you already have are skipped, and blank details can be filled in without changing what you entered.

## Pick something to play

![A random pick](screenshots/random-pick.png)

Click **Pick something to play** on the Dashboard and the app chooses a title at random from your whole inventory: records, CDs and tapes together. Click **Pick another** if you're not in the mood. Nothing repeats until every title has had a turn.

## Look up year and label

Enter an artist and album, a catalog number, or both, then click **Look up year and label**. Only blank fields are filled, and nothing is saved until you click **Add to inventory** or **Save changes**.

MusicBrainz is a free, volunteer-run service. It limits how often it can be used and is sometimes too busy to answer.

## Privacy

The app has no tracking or analytics, and it works offline. It contacts the internet only when you click **Look up year and label**, which sends the artist, album and catalog number you entered to musicbrainz.org.

## Browser support

| Browser | What works |
| --- | --- |
| Chrome and Edge | Everything |
| Firefox and Safari | Everything except saving to a data file. Use backups instead. |

The app has been tested most in Chrome. Please report problems in other browsers.

## For developers

`Music Inventory.html` holds everything: HTML, CSS, readable JavaScript and embedded fonts. There are no dependencies and no build step. Open the file in an editor, change it and refresh the page. The long lines near the top are the fonts.

If you fork this project, keep your own `music-inventory-data.json` out of it. The included `.gitignore` does this when you use Git, but not when you upload files through the GitHub website.

## Credits and license

Released under the [MIT License](LICENSE): free to use, change and share, including commercially, as long as the license notice stays with it.

The embedded fonts belong to their authors and keep their own licenses, listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). Album details come from [MusicBrainz](https://musicbrainz.org). This project is not affiliated with MusicBrainz.
