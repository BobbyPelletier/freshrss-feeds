# freshrss-feeds

OPML feed lists for FreshRSS, served from this public repo so FreshRSS can use them as
**dynamic OPML** categories. Edit a file, push to `main`, and FreshRSS picks up the change
the next time it refreshes the category.

| File | FreshRSS category | Dynamic OPML URL |
|---|---|---|
| `pro-av.opml` | Pro AV | https://raw.githubusercontent.com/BobbyPelletier/freshrss-feeds/main/pro-av.opml |
| `digital-signage.opml` | Digital Signage | https://raw.githubusercontent.com/BobbyPelletier/freshrss-feeds/main/digital-signage.opml |
| `iptv.opml` | IPTV | https://raw.githubusercontent.com/BobbyPelletier/freshrss-feeds/main/iptv.opml |
| `healthcare-av.opml` | AV in Healthcare | https://raw.githubusercontent.com/BobbyPelletier/freshrss-feeds/main/healthcare-av.opml |
| `education-av.opml` | AV in Education | https://raw.githubusercontent.com/BobbyPelletier/freshrss-feeds/main/education-av.opml |
| `cybersecurity.opml` | Cyber Security | https://raw.githubusercontent.com/BobbyPelletier/freshrss-feeds/main/cybersecurity.opml |
| `android-tv.opml` | Android TV / AOSP | https://raw.githubusercontent.com/BobbyPelletier/freshrss-feeds/main/android-tv.opml |
| `all-feeds.opml` | (all, nested) | For a one-time import, not dynamic use |

## Using a file as a dynamic OPML

In FreshRSS: **Subscription management**, add or edit a category, set **Dynamic OPML** to
the URL above, and save. Each file must hold the feeds for one category only.

## Adding a feed

Add an `<outline type="rss" ... xmlUrl="..."/>` line to the right file, then check it still
parses:

```powershell
py -c "import xml.etree.ElementTree as E,glob;[E.parse(f) for f in glob.glob('*.opml')];print('ok')"
```

Keep `all-feeds.opml` in step if you use it.
