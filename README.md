# Magnus Circle mod catalog

This repository is the shared list for [Magnus Circle Mods](https://github.com/Malaki1453/MagnusCircleMod).

`catalog.json` is what search reads. `mods/` holds the zip files. A mod is not in search until its pull request is merged into `main`.

## Download

The manager reads `catalog.json` from this repo and downloads the zip named in each entry. Anyone can search and download without a GitHub account.

## Upload

Upload in the manager opens a pull request. The branch is named `submit/…` and adds the zip plus a catalog entry. Merging that pull request publishes the mod.

You can also accept it in the app: sign in, open Submissions, and choose Accept. That merges the same pull request.

## Sign-in

Upload uses GitHub’s device flow. The client id lives in `oauth.json`. Leave `clientId` empty until an OAuth app exists. Do not commit a client secret.

To turn sign-in on:

1. Open GitHub → Settings → Developer settings → OAuth Apps → New OAuth App.
2. Homepage URL: `https://github.com/Malaki1453/MagnusCircleMods`
3. Authorization callback URL: `http://localhost`
4. After the app exists, enable Device Flow.
5. Copy the client id into `oauth.json` and commit that file. Keep the client secret off this repo.
