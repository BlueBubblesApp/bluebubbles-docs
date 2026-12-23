---
description: >-
  Build a website with Claude Code, Codex, or Cursor, host it free on GitHub
  Pages, and update it by texting your Mac.
---

# Run Your Website by Text

This guide gives you, or someone you help, a web developer you can text. You build a website with an AI coding agent and put it online. After that, a text that starts with an emoji you choose is a request: the agent does the work, and the answer comes back in the same chat with a private preview. Nothing goes live until it's approved.

It works in a chat you already have. Here, Sam looks after his mom's bakery website, and the server runs on Sam's Mac:

> **Mom:** Are you still coming on Sunday?
>
> **Mom:** 🛠️ Change the opening hours to 8 to 4 and add this photo to the home page
>
> **Sam's Mac:** 🤖 On it.
>
> **Sam's Mac:** 🤖 I updated the opening hours and put your photo under the welcome text.\
> Preview: https://quiet-blue-fox.trycloudflare.com\
> Text "🛠️ publish" to put it live.
>
> **Sam:** 🛠️ publish
>
> **Sam's Mac:** 🤖 It's live: https://example.com

The question about Sunday is never passed to the agent, because it doesn't start with 🛠️.

{% hint style="info" %}
This guide needs **BlueBubbles Server 2.0 or newer**, which has the MCP server built in. The MCP server is free to use and doesn't need the Private API.
{% endhint %}

## How it fits together

| Piece | What it does |
| --- | --- |
| **Astro** | Turns the files in your project into a fast, simple website |
| **GitHub Pages** | Hosts the website for free, at your own domain if you have one |
| **Your coding agent** | Makes the changes you ask for |
| **BlueBubbles MCP server** | Reads your texts and sends the replies |
| **`site-texts`** | A small script that connects them, and the part that publishes when you approve |

`site-texts` checks one chat every 10 seconds. When a request arrives, it asks the agent to edit the site, builds it, and texts back a link to the result. The agent only runs when there's a request, so waiting costs nothing.

The agent isn't connected to BlueBubbles itself. A BlueBubbles access token can read **all** of your chats, so the script keeps it and passes along only the requests.

## Before you start

You need:

* A Mac that stays on, running BlueBubbles Server 2.0 or newer. See [Prevent macOS from Sleeping](../../basic-guides/preventing-macos-from-sleeping.md).
* A free [GitHub](https://github.com/signup) account.
* An account for one coding agent: Claude Code, Codex, or Cursor. Requests count toward that plan's usage or are billed to it.
* A domain name, if you want one. Your site also works at `your-username.github.io`.

### Choose a chat

Use any one-to-one iMessage chat on the Mac. Group chats aren't supported.

| Chat | Good for | Emoji needed? |
| --- | --- | --- |
| **A chat you already have**, such as with your mom | Letting someone else ask for changes, and approving them yourself if you want | Yes, so normal conversation is ignored |
| **A Mac with its own Apple Account** | Texting the Mac like any other contact | No |
| **Yourself**, when the Mac uses your Apple Account | Running your own site. Your phone may not notify you of replies, because they come from your own account. | Only if you also use that chat for notes |

In a chat you already have, the replies are sent from your account, so they look like texts from you that start with 🤖. Tell the other person what to expect first.

Use iMessage, not SMS, because the sender of an SMS can be faked.

## 1. Install the tools

Install [Homebrew](https://brew.sh), then run this in Terminal:

```bash
brew install node gh cloudflared
```

Check your Node.js version. Astro needs 22.23.4 or newer, and an even number such as 22 or 24:

```bash
node --version
```

Sign in to GitHub. Choose **HTTPS**, and answer **Yes** when it asks to authenticate Git:

```bash
gh auth login
```

Then install one coding agent and sign in to it:

{% tabs %}
{% tab title="Claude Code" %}
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Open a new Terminal window, run `claude`, and follow the sign-in steps.
{% endtab %}

{% tab title="Codex" %}
```bash
npm install -g @openai/codex
```

Run `codex` and follow the sign-in steps.
{% endtab %}

{% tab title="Cursor" %}
Cursor's command-line agent is now Grok Build, and its command is `grok`:

```bash
curl -fsSL https://x.ai/cli/unified/install.sh | bash
```

Open a new Terminal window, run `grok`, and follow the sign-in steps. You can still use the Cursor app to build the site in step 2.
{% endtab %}
{% endtabs %}

## 2. Build the first version

Create an empty Astro site. This guide keeps it in `~/Sites/my-site`:

```bash
mkdir -p ~/Sites && cd ~/Sites
npm create astro@latest my-site -- --template basics --install --git --yes
cd my-site
```

Start your agent in that folder (`claude`, `codex`, or `grok`) and describe the site you want. For example:

```
Build me a website with Astro in this folder.

It's for: <your business, project, or yourself>
Pages: <home, about, contact>
Style: <a sentence or two, or a site you like>

Rules:
- Keep it a static site that works on GitHub Pages: no server code and no database.
- Make it look good on a phone first, then on a computer.
- Don't invent facts. Where you need something from me, ask, or leave a clear placeholder.
- Add notes on the site's structure and style to AGENTS.md, so later changes stay
  consistent.
- Run npm run build before you finish and fix any errors.
```

To see the site while you work, run this in a second Terminal window and open the address it prints:

```bash
cd ~/Sites/my-site && npm run dev
```

Keep asking for changes until you like it, then save your work:

```bash
git add -A && git commit -m "First version"
```

## 3. Put it on GitHub Pages

Name the repository `your-username.github.io`, using your own GitHub username. With that name, your site lives at `https://your-username.github.io`. With any other name, it's in a subfolder until you add a domain, which needs [extra Astro settings](https://docs.astro.build/en/guides/deploy/github/).

{% hint style="warning" %}
Free GitHub accounts can only use Pages with a **public** repository. Anyone can read the files in it and its history, so never put passwords or private information in your site's folder.
{% endhint %}

1. Create the repository and upload your site:

   ```bash
   gh repo create your-username.github.io --public --source . --push
   ```

2. On GitHub, open the repository and go to **Settings > Pages**. Under **Source**, choose **GitHub Actions**.

3. In `astro.config.mjs`, set your site's address:

   ```js
   import { defineConfig } from 'astro/config';

   export default defineConfig({
     site: 'https://your-username.github.io',
   });
   ```

   If your agent added other settings to this file, keep them and only add the `site` line.

4. Create the file `.github/workflows/deploy.yml`:

   ```yaml
   name: Deploy to GitHub Pages

   on:
     push:
       branches: [main]
     workflow_dispatch:

   permissions:
     contents: read
     pages: write
     id-token: write

   jobs:
     build:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v7
         - uses: withastro/action@v6

     deploy:
       needs: build
       runs-on: ubuntu-latest
       environment:
         name: github-pages
         url: ${{ steps.deployment.outputs.page_url }}
       steps:
         - id: deployment
           uses: actions/deploy-pages@v5
   ```

5. Upload both changes:

   ```bash
   git add -A && git commit -m "Publish to GitHub Pages" && git push
   ```

The **Actions** tab on GitHub shows the progress. When it turns green, open your site. From now on, everything pushed to `main` goes live.

## 4. Add your domain (optional)

1. **Verify that you own the domain.** On GitHub, click your profile picture, then **Settings > Pages > Add a domain**, and follow the steps. This stops anyone else from using your domain with their own GitHub Pages site.

2. **Tell GitHub about it.** In your *repository's* **Settings > Pages**, enter the domain under **Custom domain** and click **Save**. Do this before changing your DNS.

3. **Add these records** where you manage the domain's DNS. Remove any default "parking" records for the same names, but leave email records (MX and TXT) alone.

   | Type | Name | Value |
   | --- | --- | --- |
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |
   | CNAME | `www` | `your-username.github.io` |

4. **Change `site`** in `astro.config.mjs` to `https://example.com`, using your domain, then commit and push:

   ```bash
   git add -A && git commit -m "Use my domain" && git push
   ```

5. **Turn on Enforce HTTPS** in the repository's **Settings > Pages**.

DNS changes and the HTTPS option can each take up to 24 hours. If the page still shows an error after that, compare your records with [GitHub's guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

## 5. Turn on the MCP server

If the chat you chose is new, send any text in it first so it exists on the Mac.

In BlueBubbles on the Mac:

1. Open **Integrations > MCP Server** and switch it on.
2. Leave **Reachable From** set to **This Mac only**.
3. Turn on **Allow Sending** and set **Sends Per Hour** to `60`. A change and its approval use about four.
4. Click **New Token…** and set it up like this:
   * **Name:** `Website`
   * **What It May Do:** turn on **View photos and attachments** and **Send messages and reactions**. Leave **Look up contacts** off.
   * **Lifetime:** texting stops working when the token expires, so note the date or choose **Does not expire**.
   * **Only These Chats:** on, with only the chat you chose. The token then can't text any other chat.
5. Copy the token. It's shown only once.

## 6. Set up site-texts

1. Make a folder for the script, **outside** your website's folder so it's never published:

   ```bash
   mkdir -p ~/site-texts && cd ~/site-texts
   ```

2. Copy the script from [The site-texts Script](site-texts-script.md) into a file there called `site-texts.mjs`.

3. Create `config.json` in the same folder:

   ```json
   {
     "token": "your-access-token",
     "chat": "",
     "trigger": "🛠️",
     "from": "anyone",
     "publishers": "me",
     "site": "/Users/you/Sites/my-site",
     "url": "https://example.com",
     "agent": "claude",
     "previewEmail": "you@example.com"
   }
   ```

   | Setting | What to enter |
   | --- | --- |
   | `token` | The access token from step 5 |
   | `chat` | Leave it empty for now |
   | `trigger` | The emoji that starts a request. Leave it empty to treat every text as one. |
   | `from` | Whose texts count as requests: `them` (the other person), `me` (whoever's account is on the Mac), or `anyone` (both of you) |
   | `publishers` | Who can approve a change: `them`, `me`, or `anyone`. Leave it empty for the same people as `from`. |
   | `site` | The full path to your website's folder |
   | `url` | Your site's address |
   | `agent` | `claude`, `codex`, or `grok` |
   | `previewEmail` | Your email address. Opening a preview then asks for a code sent to it. For more than one person, separate the addresses with commas. Leave it empty to skip the code, but then **anyone with the link** can see the preview. |

   Common setups:

   | Chat | `trigger` | `from` | `publishers` |
   | --- | --- | --- | --- |
   | With someone else, and you approve | `🛠️` | `anyone` | `me` |
   | With someone else, and they can approve too | `🛠️` | `anyone` | `anyone` |
   | The Mac has its own Apple Account | empty | `them` | empty |
   | Yourself | empty | `me` | empty |

   If your server doesn't use port 1234, or uses HTTPS, also add `"server": "http://localhost:1234/api/v2/mcp"` with the right address.

4. Make the file readable only by you:

   ```bash
   chmod 600 config.json
   ```

5. List your chats, and copy the ID next to the right one into `chat`:

   ```bash
   node site-texts.mjs chats
   ```

## 7. Try it

Start the script:

```bash
node site-texts.mjs
```

When it says **Watching for texts**, text a small change, such as "🛠️ Add an exclamation mark to the main heading". Leave out the emoji if you didn't set one. You should get "On it" within about 20 seconds, then a preview link once the agent finishes.

Open the preview. If it looks right, text **🛠️ publish**. Otherwise, text what to change.

Once that works, press **Ctrl+C** and set it to run in the background whenever you're logged in:

```bash
node site-texts.mjs install
```

## Everyday use

If you set a trigger, start each of these with it, such as **🛠️ publish**.

| Text | What happens |
| --- | --- |
| Any change, in your own words | The agent makes it and you get a preview |
| A photo, with a note about where it goes | The photo is added to the site. Send the photo and note together. |
| A question, such as "What pages do I have?" | You get an answer, and nothing changes |
| **preview** | You get the current preview link |
| **publish** | Everything you've previewed goes live |
| **discard** | All unpublished changes are dropped |

* **Changes add up.** You can text several in a row and publish them together.
* **To undo something that's live,** text what to change back, then publish.
* **Send publish by itself, after the preview arrives.** If you send it any earlier, the script asks you to look first.
* **The preview link changes** when the Mac or the script restarts. Text **preview** for the new one.
* **Photos** are resized to at most 1,568 pixels on the long side. For larger images, videos, or PDFs, add the file on the Mac.
* **If you edit the site on the Mac,** commit your work when you finish. The script moves uncommitted changes aside before it starts a request. `git stash list` shows them.

## Staying safe

* **Anyone who can text this chat as one of you can ask for changes,** and publish them if `publishers` allows it. That includes someone holding an unlocked phone. Set `publishers` to `me` if you want the last word.
* **The emoji isn't a password.** It only separates requests from conversation. `from` and `publishers` decide who can do what.
* **Keep the token private.** It can read all of your chats, not just this one. If it leaks, click **Revoke** next to it in **Integrations > MCP Server** and create a new one.
* **The script decides when to publish, not the agent.** The agent is told never to publish, and a normal request doesn't need it to. It still runs on your Mac under your account, so only use an agent you trust there.
* **Read the preview.** Agents make mistakes, especially with prices, dates, and names.

## Troubleshooting

The script writes what it's doing to `~/site-texts/site-texts.log` when it runs in the background.

| Problem | What to do |
| --- | --- |
| No reply at all | Check that BlueBubbles is running, that the text started with your `trigger`, and that `chat` and `from` match who is texting. Then look at the log. |
| `BlueBubbles answered HTTP 401` | The token is wrong, expired, or revoked. Create a new one and update `config.json`. |
| `BlueBubbles answered HTTP 403` | The MCP Server is switched off. |
| `BlueBubbles answered HTTP 404` | Use `localhost` in the `server` address, and check the port. |
| `Sending is switched off` | Turn on **Allow Sending**. |
| `cloudflared gave no link` | Check the Mac's internet connection. Run `brew upgrade cloudflared` if you use `previewEmail`, which needs version 2026.9.2 or newer. |
| The agent "stopped with an error" | Run the agent once in your site's folder and check that you're signed in. |
| "Publishing failed" | Open the link in the text to see why, then text the error back as a request. |
| `git push failed` | The site was changed on GitHub. In the site's folder, run `git pull --rebase`, then text **publish** again. |

To apply a change to `config.json`, run `node site-texts.mjs install` again. To stop texting for good:

```bash
launchctl bootout gui/$(id -u)/site-texts; rm ~/Library/LaunchAgents/site-texts.plist
```

Then revoke the token in BlueBubbles. Your website stays online.
