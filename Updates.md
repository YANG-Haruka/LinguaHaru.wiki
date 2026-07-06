# Updates

LinguaHaru checks for new versions and can update itself.

## On startup

When the app starts, it checks for a newer release in the background. If one is available, it asks whether you'd like to update. You can update then, or dismiss it — you can always check again later in **Settings**.

## Check manually

Open **Settings → About**. It shows your current version and a **Check for Updates** button:

* If a newer version exists, you get the update prompt.
* If not, it tells you you're on the latest version.
* If it can't reach the update server, it says so — try again later.

## How updating works

* For a **portable build**, LinguaHaru can download and swap in the new version in place, keeping your installed **plugins, models and settings**.
* Downloads are **SHA-256 verified**, and the update is **rollback-safe** if anything goes wrong.
* Otherwise, the update prompt opens the download page for you to grab the new release.

## Notes

* Update checks and downloads use China-friendly mirrors, so they work on mainland networks.
* Your models and settings live in `data/` next to the executable and persist across updates.
