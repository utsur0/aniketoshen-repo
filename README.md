# PS5 Payload Manager AniketosHEN Repository

An auto-updating custom repository feed that adds **AniketosHEN** by Andrew-dll's [AniketosHEN_2.0](https://github.com/Andrew-dll/AniketosHEN_2.0) to itsPLK's [PS5 Payload Manager](https://github.com/itsPLK/ps5-payload-manager).

## How to Add to PS5 Payload Manager

1. Open the **`payloads.json`** file in this repository and click the **Raw** button.
2. Copy the `https://githubusercontent.com` URL from your browser's address bar.
3. On your PS5, open **Payload Manager** → **Settings** (gear icon) → **Manage Sources** → **Add Source**.
4. Paste the Raw URL and select **Add**.

## How It Works

* **Automatic Updates:** A GitHub Actions workflow checks [`Andrew-dll/AniketosHEN_2.0`](https://github.com) every 6 hours for new releases.
* **Verified Downloads:** Whenever a new `.elf` release is published, `payloads.json` updates automatically with the latest download link, version tag, and SHA-256 checksum.
