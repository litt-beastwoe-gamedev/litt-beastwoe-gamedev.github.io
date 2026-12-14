# beastwoegames.com

Source of the studio website, served by GitHub Pages from the public repo `litt-beastwoe-gamedev/litt-beastwoe-gamedev.github.io` (custom domain beastwoegames.com once DNS points there; changed from beastwoe.com on 14 Dec 2026, which stays on Adobe Portfolio). Copy changes from here to that repo.

- `index.html`: studio home page with Nexus Rush.
- `delete-account.html`: how to delete a Nexus Rush account (in the game, or by email). Google Play's Data safety form links to `https://beastwoegames.com/delete-account.html`.
- `app-ads.txt`: must match `idler/Server/StoreConfig/app-ads.txt` (AdMob publisher `pub-5415332694027030`). AdMob reads it from `https://beastwoegames.com/app-ads.txt`, the developer website on the store listings.
- `CNAME`: GitHub adds it when the custom domain is set, which happens only once beastwoegames.com's DNS points at GitHub Pages (see docs/jake-admob-dns.md).
