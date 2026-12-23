---
description: The script that connects your texts, your coding agent, and your website
---

# The site-texts Script

This script goes with [Run Your Website by Text](README.md). Save it as `~/site-texts/site-texts.mjs`. It needs nothing installed beyond the tools in that guide, and you shouldn't need to change it: all of its settings are in `config.json`.

{% hint style="warning" %}
Keep `config.json` out of your website's folder. It contains your BlueBubbles access token.
{% endhint %}

{% code title="site-texts.mjs" lineNumbers="true" %}
```javascript
#!/usr/bin/env node
// site-texts: change your website by texting yourself.
//
//   node site-texts.mjs chats     list your newest chats, to find the one with yourself
//   node site-texts.mjs           watch for texts (Ctrl+C stops it)
//   node site-texts.mjs install   keep it running in the background, from login
//
// It reads and sends texts through the BlueBubbles MCP server, and hands each request to a
// coding agent. The agent never gets the BlueBubbles token and never publishes anything:
// this script does the texting, and it pushes only after you text "publish".

import { spawn, spawnSync } from "node:child_process";
import { randomUUID } from "node:crypto";
import fs from "node:fs";
import os from "node:os";
import path from "node:path";
import { setTimeout as sleep } from "node:timers/promises";
import { fileURLToPath } from "node:url";

const script = fs.realpathSync(fileURLToPath(import.meta.url));
const home = path.dirname(script);
const stateFile = path.join(home, "state.json");
const config = {
  server: "http://localhost:1234/api/v2/mcp",
  agent: "claude", // "claude", "codex" or "grok"
  trigger: "", // an emoji that marks a text as a request; empty means every text is one
  previewEmail: "", // only this address can open a preview, with an emailed PIN
  previewUrl: "", // set to use your own tunnel instead of a Cloudflare quick tunnel
  port: 4321,
  pollSeconds: 10,
  ...JSON.parse(fs.readFileSync(path.join(home, "config.json"), "utf8")),
};
const MARK = "🤖 "; // starts every reply, so the script never answers itself
const AGENT_MINUTES = 15;

let state = fs.existsSync(stateFile) ? JSON.parse(fs.readFileSync(stateFile, "utf8")) : {};
const save = (changes) => {
  state = { ...state, ...changes };
  fs.writeFileSync(stateFile, JSON.stringify(state, null, 2));
};
const log = (...parts) => console.log(new Date().toLocaleString(), ...parts);

// ---- BlueBubbles, over MCP ----

async function tool(name, args) {
  const response = await fetch(config.server, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${config.token}`,
      "Content-Type": "application/json",
      Accept: "application/json, text/event-stream",
      "MCP-Protocol-Version": "2025-11-25",
    },
    body: JSON.stringify({
      jsonrpc: "2.0", id: randomUUID(), method: "tools/call", params: { name, arguments: args },
    }),
    signal: AbortSignal.timeout(90_000),
  });
  if (!response.ok) throw new Error(`BlueBubbles answered HTTP ${response.status}`);
  const { result, error } = await response.json();
  if (error) throw new Error(error.message);
  if (result.isError) throw new Error(result.content[0].text);
  return result;
}

const readChat = async (limit) =>
  (await tool("get_chat_messages", { chat_id: config.chat, limit })).structuredContent.messages;

let lastSend = 0;
async function reply(text) {
  await sleep(Math.max(0, lastSend + 3500 - Date.now())); // the server wants 3 s between sends
  const message = {
    chat_id: config.chat, text: (MARK + text).slice(0, 1900), client_request_id: randomUUID(),
  };
  // Retrying with the same client_request_id cannot send the text twice.
  for (let attempt = 1; ; attempt++) {
    try {
      await tool("send_message", message);
      lastSend = Date.now();
      return true;
    } catch (error) {
      log(`could not text you (try ${attempt}):`, error.message);
      if (attempt === 3) return false;
      await sleep(5000);
    }
  }
}

const say = (word) => `"${config.trigger ? `${config.trigger} ` : ""}${word}"`;
const INVISIBLE = "[\\uFE0F\\u200D]"; // an emoji can be sent with or without these
const TRIGGER = new RegExp(`^${[...config.trigger.replace(/[\uFE0F\u200D]/g, "")]
  .map((c) => c.replace(/[.*+?^${}()|[\]\\]/g, "\\$&") + `${INVISIBLE}*`).join("")}`, "u");

/**
 * The requests among some texts, oldest first, without their trigger.
 *
 * Messages can store a text to yourself twice: as sent, and as received. Only the sent copy
 * counts, so nobody else can give a command even if the wrong chat was chosen, and two
 * copies made within two seconds of each other are one text.
 */
function requestsIn(messages) {
  const recent = state.recent ?? [];
  const texts = messages
    .map((m) => ({ ...m, text: (m.text ?? "").replaceAll("\uFFFC", "").trim() }))
    .filter((m) => m.is_from_me && !m.text.startsWith(MARK.trim()) &&
      !m.reaction_to && !m.is_unsent && (m.text || m.attachments.length > 0))
    .filter((m) => {
      const what = JSON.stringify([m.text, m.attachments.map((a) => [a.name, a.size_bytes])]);
      const at = Date.parse(m.sent_at);
      if (recent.some((r) => r.what === what && Math.abs(r.at - at) <= 2000)) return false;
      recent.push({ what, at });
      return true;
    });
  save({ recent: recent.slice(-20) });
  const marked = texts.filter((m) => TRIGGER.test(m.text));
  // A photo can arrive as its own text, so it counts when a request came with it.
  return texts
    .filter((m) => marked.includes(m) || (!m.text && marked.length > 0))
    .map((m) => ({ ...m, text: m.text.replace(TRIGGER, "").trim() }));
}

/** The texts that arrived since the last look, oldest first. */
async function newTexts() {
  const [newest] = await readChat(1);
  if (!newest || state.seen?.includes(newest.message_id)) return [];
  if (!state.seen) { // the first run: do not act on old texts
    save({ seen: (await readChat(20)).map((m) => m.message_id), since: newest.sent_at });
    return [];
  }
  await sleep(5000); // a photo and its caption can arrive separately
  const messages = await readChat(20);
  const fresh = messages.filter((m) =>
    !state.seen.includes(m.message_id) && Date.parse(m.sent_at) >= Date.parse(state.since));
  save({ seen: messages.map((m) => m.message_id), since: messages.at(-1).sent_at });
  return requestsIn(fresh.reverse());
}

/** Saves a texted photo into the site, where the agent can use it. */
async function savePhoto({ attachment_id, kind }) {
  if (kind !== "image") return `(A ${kind} was attached. Only photos can be used.)`;
  try {
    const { content } = await tool("get_attachment", { attachment_id });
    const image = content.find((part) => part.type === "image");
    const name = `text-${Date.now()}.${image.mimeType === "image/png" ? "png" : "jpg"}`;
    const folder = path.join(config.site, "src/assets/texts");
    fs.mkdirSync(folder, { recursive: true });
    fs.writeFileSync(path.join(folder, name), Buffer.from(image.data, "base64"));
    return `(Photo attached: src/assets/texts/${name})`;
  } catch (error) {
    return `(A photo was attached but could not be read: ${error.message})`;
  }
}

// ---- The site ----

function run(command, args, { minutes = 5, quiet = false } = {}) {
  return new Promise((resolve) => {
    const child = spawn(command, args, { cwd: config.site, stdio: ["ignore", "pipe", "pipe"] });
    const timer = setTimeout(() => child.kill(), minutes * 60_000);
    let out = "", all = "";
    child.stdout.on("data", (data) => { out += data; all += data; });
    child.stderr.on("data", (data) => { all += data; });
    child.on("error", (error) => { all += error.message; });
    child.on("close", (code) => {
      clearTimeout(timer);
      if (code !== 0 && !quiet) log(`${command} ${args[0]} failed:`, all.slice(-1500));
      resolve({ ok: code === 0, out: out.trim(), all: all.trim() });
    });
  });
}
const git = async (...args) => {
  const result = await run("git", args);
  if (!result.ok) throw new Error(`git ${args[0]} failed: ${result.all.slice(-300)}`);
  return result.out;
};
const build = () => run("npm", ["run", "build"], { quiet: true });
const changed = async () => (await git("status", "--porcelain")) !== "";
const drafts = async () => Number(await git("rev-list", "--count", "origin/main..HEAD"));

const RULES = `You maintain the Astro website in this folder. Its owner texts you changes.
- Make the change they ask for by editing files here, and nothing they did not ask for.
- Do not commit, push, deploy, or change anything in .github. That is handled for you.
- The site is built after you finish, and the owner is sent a preview link.
- Your last message is texted to them: plain text, no Markdown, three sentences at most.
- If you need an answer first, change nothing and ask one short question.`;

const AGENTS = {
  claude: (prompt, session, isNew) => ["claude", [
    "-p", prompt, isNew ? "--session-id" : "--resume", session,
    "--permission-mode", "acceptEdits", "--strict-mcp-config",
  ]],
  codex: (prompt, _session, isNew) => ["codex", [
    "exec", "--sandbox", "workspace-write", ...(isNew ? [] : ["resume", "--last"]), prompt,
  ]],
  grok: (prompt, session, isNew) => ["grok", [
    "-p", prompt, isNew ? "--session-id" : "--resume", session,
    "--permission-mode", "acceptEdits", "--sandbox", "workspace",
  ]],
};

async function askAgent(request) {
  const isNew = !state.session;
  const session = state.session ?? randomUUID();
  const prompt = `${RULES}\n\n${request}`;
  const [command, args] = AGENTS[config.agent](prompt, session, isNew);
  const result = await run(command, args, { minutes: AGENT_MINUTES });
  if (!result.ok) {
    save({ session: null }); // the next request starts a fresh conversation
    throw new Error(`${config.agent} stopped with an error. See the log on your Mac.`);
  }
  save({ session });
  return result.out.slice(-1200);
}

// ---- What a text can do ----

async function edit(texts) {
  await reply("On it.");
  if (await changed()) await git("stash", "push", "-u", "-m", "site-texts: found before a request");
  const lines = [];
  for (const message of texts) {
    if (message.text) lines.push(message.text);
    for (const attachment of message.attachments) lines.push(await savePhoto(attachment));
  }
  let answer, built;
  try {
    answer = await askAgent(`They texted:\n${lines.join("\n")}`);
    if (!(await changed())) return reply(answer);
    built = await build();
    if (!built.ok) {
      answer = await askAgent(`The site no longer builds. Fix it:\n${built.all.slice(-4000)}`);
      built = await build();
    }
  } finally {
    // A request that failed must not leave half a change for the next one to publish.
    if (!built?.ok && (await changed())) {
      await git("stash", "push", "-u", "-m", "site-texts: did not finish");
      await build();
    }
  }
  if (!built.ok) return reply("I couldn't get that change to build, so I left it out.");
  if (!(await changed())) return reply(answer); // the fix was to undo the change
  await git("add", "-A");
  await git("commit", "-m", (lines[0] ?? "Update from a text").slice(0, 70));
  const shown = await reply(`${answer}\n\nPreview: ${previewUrl}\nText ${say("publish")} to put it live.`);
  save({ preview: shown ? { sha: await git("rev-parse", "HEAD"), at: Date.now() } : null });
}

async function publish(message) {
  await git("fetch", "origin", "main");
  if ((await drafts()) === 0) return reply("There's nothing new to publish.");
  const { sha, at } = state.preview ?? {};
  // Only what you were shown goes live: the previewed commit, approved after its preview.
  if (sha !== (await git("rev-parse", "HEAD")) || Date.parse(message.sent_at) < at) {
    if (!(await build()).ok) return reply("The site doesn't build right now. Text me a fix first.");
    save({ preview: { sha: await git("rev-parse", "HEAD"), at: Date.now() } });
    return reply(`Take a look first: ${previewUrl}\nThen text ${say("publish")} again.`);
  }
  await git("push", "origin", `${sha}:refs/heads/main`);
  save({ preview: null, session: null });
  await reply("Publishing now.");
  for (let i = 0; i < 60; i++) {
    await sleep(10_000);
    const { ok, out } = await run("gh", [
      "run", "list", "--commit", sha, "--limit", "1", "--json", "status,conclusion,url",
    ]);
    const deploy = ok && JSON.parse(out)[0];
    if (deploy?.status !== "completed") continue;
    return reply(deploy.conclusion === "success"
      ? `It's live: ${config.url}` : `Publishing failed: ${deploy.url}`);
  }
  await reply("Publishing is taking longer than usual. Check the Actions tab on GitHub.");
}

async function discard() {
  if ((await drafts()) === 0) return reply("There are no unpublished changes.");
  const backup = `discarded-${Date.now()}`;
  await git("branch", backup);
  await git("reset", "--hard", "origin/main");
  save({ preview: null, session: null });
  await build();
  await reply(`Done. The site matches what's live. The old draft is in the branch ${backup}.`);
}

async function handle(texts) {
  const last = texts.at(-1);
  const command = last.text.toLowerCase().replace(/[.!]+$/, "");
  const alone = texts.length === 1;
  if (alone && command === "publish") return publish(last);
  if (alone && command === "discard") return discard();
  if (alone && command === "preview") return reply(`Preview: ${previewUrl}`);
  // "publish" sent together with a change approves nothing: you have not seen it yet.
  const isCommand = (m) => /^\s*(publish|discard|preview)[.!]*\s*$/i.test(m.text);
  const requests = texts.filter((m) => !isCommand(m));
  if (requests.length && requests.every((m) => !m.text && !m.attachments.length)) {
    return reply("What should I change?");
  }
  return requests.length ? edit(requests) : reply("Send one of those at a time, please.");
}

// ---- The preview: the built site, on a link your phone can open ----

let previewUrl = config.previewUrl;
const children = [];
function keep(command, args) {
  const child = spawn(command, args, { cwd: config.site, stdio: ["ignore", "pipe", "pipe"] });
  children.push(child);
  const stopped = (why) => { log(`${command} stopped (${why})`); stop(1); };
  child.on("error", (error) => stopped(error.message));
  child.on("exit", (code) => stopped(`exit ${code}`));
  return child;
}
let stopping = false;
function stop(code) {
  if (stopping) return;
  stopping = true;
  for (const child of children) child.kill();
  process.exit(code);
}

function openTunnel() {
  const args = ["tunnel", "--url", `http://localhost:${config.port}`];
  if (config.previewEmail) args.push("--allowed-mail", config.previewEmail);
  const child = keep("cloudflared", args);
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => reject(new Error("cloudflared gave no link")), 45_000);
    let output = "";
    const look = (data) => {
      output = (output + data).slice(-20_000);
      const url = output.match(/https:\/\/[a-z0-9]+(?:-[a-z0-9]+)+\.trycloudflare\.com/)?.[0];
      if (url) { clearTimeout(timer); resolve(url); }
    };
    child.stderr.on("data", look);
    child.stdout.on("data", look);
  });
}

async function watch() {
  if (config.chat.includes(";+;")) throw new Error("Use a one-to-one chat, not a group.");
  if ((await git("branch", "--show-current")) !== "main") throw new Error("Switch to main first.");
  if (!(await build()).ok) throw new Error("The site does not build. Run: npm run build");
  previewUrl ||= await openTunnel();
  keep(path.join(config.site, "node_modules/.bin/astro"), [
    "preview", "--port", String(config.port), "--ignore-lock",
    "--allowed-hosts", new URL(previewUrl).hostname,
  ]).stdout.resume();
  log("Watching for texts. Preview:", previewUrl);
  for (;;) {
    try {
      const texts = await newTexts();
      if (texts.length) {
        log(`${texts.length} new text(s)`);
        await handle(texts).catch(async (error) => {
          log("failed:", error.message);
          await reply(`That didn't work: ${error.message}`);
        });
      }
    } catch (error) {
      log("could not read texts:", error.message);
    }
    await sleep(config.pollSeconds * 1000);
  }
}

// ---- Commands ----

async function listChats() {
  const { chats } = (await tool("list_chats", { limit: 25 })).structuredContent;
  for (const chat of chats.filter((c) => !c.is_group)) {
    console.log(`${chat.chat_id}   ${JSON.stringify((chat.last_message_preview ?? "").slice(0, 40))}`);
  }
}

async function install() {
  const label = "site-texts";
  const xml = (s) => s.replace(/&/g, "&amp;").replace(/</g, "&lt;");
  const node = fs.realpathSync(process.execPath);
  const logFile = path.join(home, "site-texts.log");
  const search = `${path.dirname(node)}:${process.env.PATH}`;
  const plist = path.join(os.homedir(), "Library/LaunchAgents", `${label}.plist`);
  fs.mkdirSync(path.dirname(plist), { recursive: true });
  fs.writeFileSync(plist, `<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
<key>Label</key><string>${label}</string>
<key>ProgramArguments</key><array><string>${xml(node)}</string><string>${xml(script)}</string></array>
<key>EnvironmentVariables</key><dict><key>PATH</key><string>${xml(search)}</string></dict>
<key>RunAtLoad</key><true/>
<key>KeepAlive</key><true/>
<key>ThrottleInterval</key><integer>60</integer>
<key>StandardOutPath</key><string>${xml(logFile)}</string>
<key>StandardErrorPath</key><string>${xml(logFile)}</string>
</dict></plist>
`);
  const domain = `gui/${process.getuid()}`;
  spawnSync("launchctl", ["bootout", `${domain}/${label}`]);
  let started = false;
  for (let i = 0; i < 10 && !started; i++) { // a copy that is still stopping refuses the first tries
    await sleep(1000);
    started = spawnSync("launchctl", ["bootstrap", domain, plist]).status === 0;
  }
  console.log(started ? `Running. Its log is ${logFile}` : "launchctl could not start it.");
}

process.on("SIGINT", () => stop(0));
process.on("SIGTERM", () => stop(0));
const commands = { chats: listChats, install, undefined: watch };
const command = commands[process.argv[2]];
if (!command) { console.error("Use: chats, install, or nothing to watch"); process.exit(1); }
Promise.resolve().then(command).catch((error) => { log(error.message); stop(1); });
```
{% endcode %}
