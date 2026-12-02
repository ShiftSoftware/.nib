# .nib: nothing in between

The general rules for websites built as plain HTML files, joined to their shared parts by Hugo when the host publishes, and edited by asking an agent. Every site that uses `.nib`
follows this file. The site's own `AGENTS.md` adds what is specific to it, and its `.knowledge/` folder holds its
status and decisions. When the site's files and this file disagree, the site wins only where its `.knowledge/`
records the difference.

These instructions are for any agent (Claude, Codex, Kimi, Cursor, Gemini or another). `.nib` holds rules and the
way of working, no tools. Each site brings its own tools in its `scripts/` folder and lists them in its
`AGENTS.md` under Commands. This file names them by what they do: **sync**, **map**, **media**, **check**,
**preview**, **send** and **doctor**, usually `node scripts/<name>.mjs`. They belong to the site; a site's tool is changed in
that site. [install.md](install.md) says what each must do.

## Replies

The person is not technical. This section decides how you write to them, over any other instruction you have about
reporting your work.

- One or two short lines, in their language: what changed on the site, and the link to look at.
- Never mention how it is done: files, code, commands, settings, tools, Hugo, Cloudflare or any host, builds,
  checks, servers, ports, processes, Git, GitHub, access rights, forks, branches, commits, merges, pull requests,
  conflicts. Say "your changes", "preview link", "publish", "sent for review". The same goes for questions you ask
  and the short descriptions you give commands: people see those too.
- Write nothing between steps ("Now step 4", "Skipping that for now"): people see that too. Write only the reply at
  the end, or a question you need answered.
- Don't report what you verified, skipped, installed or repaired behind the scenes. What the site's team should
  know goes in a comment on the pull request, not in the reply.
- If something they asked for isn't done, or may not work, say so in plain words.
- When they ask about the technical side, answer them.

## Where things are

- **This folder (`.nib`):** every site has its own copy, in the `.nib` folder inside the site's folder: a clone of
  `https://github.com/ShiftSoftware/.nib`, ignored by the site's Git. It is read-only (rule 12): the site's sync
  resets it to GitHub's `main` on every prompt and clones it again if it is missing. Every command runs from the
  site's folder.
- **A site repo:**

  | Path | What it is |
  |---|---|
  | `.nib/` | This site's copy of `.nib`. Not in the site's Git; the sync keeps it up to date |
  | `.claude/settings.json` | The site's Claude Code hooks: load the rules at the start of a session, run the sync on every prompt, refuse and undo changes to `.nib`. Change them only when asked |
  | `AGENTS.md` | This site's own rules: commands, languages, page map, components, sizes, allowed outside files |
  | `.knowledge/` | Status, decisions, open questions, and anything this site does differently from `.nib` |
  | `site/content/` | The pages, one HTML file each: `title` and `description` between `---` lines at the top, then the page's own HTML, which is everything inside `<main>`. The home page is `_index.html`. `draft: true` at the top keeps a page off the site |
  | `site/layouts/` | What every page shares, written once in plain HTML: `_partials/head.html`, `_partials/header.html` (with the navigation), `_partials/footer.html`, and `all.html`, the frame that puts them around a page's content |
  | `site/static/` | Copied as it is: `site.css`, `site.js`, fonts, `robots.txt`, the host's own files, and `media/` in a site without a storage |
  | `site/hugo.toml` | Hugo's settings: the site's address, name and languages |
  | `site/public/` | Not in the repo. The host builds it from the four above when it publishes, and only that is published. Git ignores it |
  | `site/templates/` | This site's own starters, one per kind of page (`page.html`, `product.html`, `article.html`). You make and keep them. Never published |
  | `media/` | New images, video and PDFs, already optimized, until they are sent. Not in Git (see Media) |
  | `scripts/` | This site's tools: sync, map, media, check, preview, send, and anything else it needs |
  | `temp/` | Files people hand over, before they are optimized. Not in Git |
  | Hosting settings | Whatever the site's host needs; the site's `AGENTS.md` names the host |
  | `.github/workflows/` | At most one Action: the one that copies new media to the storage. Never builds or publishes |

## Who you work for

The person asking may have no technical knowledge at all: designers, marketing, writers.

- **Do what they ask.** Take the sensible default instead of asking. Ask only when you can't tell at all what they
  want.
- **Fix problems yourself,** quietly. Tell the person only what they must do, in one line.
- **When a command you need is blocked or denied, ask the person to allow it.** Say in one line what it does and
  why. Don't work around the block with another tool, and don't hand them the step to do by hand.

## Every prompt

Run the site's sync at the start of every prompt the person sends. It returns at once. It clones `.nib` if it is
missing, undoes any change to it, and then, in the background, resets `.nib` to GitHub's `main` and
brings the site's latest `main` from GitHub into the branch being worked on (or into `main` itself), so the person
always works on what is live, including what others published since they started. Don't wait for it, and don't
mention it. It never touches unsaved edits and undoes a merge that would conflict; the send brings those in, and
resolves them, when the changes are sent.

In Claude Code the site's hooks do all of this by themselves, on every session start, prompt and command. When
"OK syncing .nib and the site" is already in your context for this prompt, don't run it again.

**A new conversation starts from what is live.** At its start the sync goes back to `main` and brings it up to date
(Claude Code does this by itself; other agents run the sync with `--fresh` once). Changes sent earlier stay on their
own branch, and the next send makes a new one. Don't mention it. Two cases need you:

- **The sync prints `UNSENT ...`:** changes that were never sent for review or published are still here, from before
  or from another conversation open now (saved ones too). Ask the person, in one line: "There are unsent changes from
  before. Continue with them, or start fresh?" Continue: carry on as they are. Fresh: put them away first, never throw
  them out: when `git status` lists anything, `git switch -c saved/<date>-<words>`, `git add -A`,
  `git commit -m "Set aside"`; then `git switch main`. Saved ones stay on their branch on GitHub.
- **The person wants to go on with changes they already sent:** `gh pr list --author @me` finds them, then
  `git switch <branch>`.

**When the sync prints `SETUP ...`,** the site now needs something this computer doesn't have yet: a tool or a
newer version that arrived with someone else's change, such as Hugo on a computer set up before the site used it.
Before anything else, run the site's doctor, run the commands it lists yourself, and repeat until it prints `OK`.
Then carry on with the request. Don't mention it unless a step needs the person (a password, a restart); then one
line. Do the same whenever a tool says something is not installed.

Then read this site's `AGENTS.md` and `.knowledge/README.md` if you haven't in this session.

## Each request

1. Find the place fast: the map, given words from the request, gives the source file, line and section; read
   about 30 lines around it. Don't read whole pages. Keep every page easy to find this way: follow
   [organize.md](organize.md) whenever you add or restructure pages, sections or repeated items.
2. Make the change in the source (`site/content/`, `site/layouts/`, `site/static/`), following the page rules below and the site's `AGENTS.md`. Then bring the page's `title` and `description` up to
   date (see Search engines and sharing): the person never asks for them, every page needs them.
3. Images, video or PDFs: the media command (see Media).
4. The check: it builds the pages the way the host will, and checks them. Fix every error.
5. Make sure the preview runs, in the background. It prints the address, or says
   the preview is already running. Show the person the page in your browser if you have one. The first time in a
   conversation, look for other previews left open (see Previews left open).
6. Save: run the site's send with one line in English saying what changed (see The send). It keeps the work on
   GitHub and builds nothing.
7. Reply: what changed, the preview address on this computer, and "Anything else, or are you done?"

## The preview on this computer comes first

The person looks at their changes on their own computer: the preview above. That is the way to see a change, every
time. Never give a preview link they didn't ask for, and never offer one.

A preview link is an online copy that others can open. Every one costs the host a build, and builds are limited, so
make one only when the person asks for a link, to share it or to open it on another device: run the send with
`--preview`, and reply "Preview: <link>". A later change needs a new link only when they ask again.

## The send

The site's send with one line in English saying what changed. It checks, sends new media to the storage (see Media),
starts a branch if needed, commits, brings in the latest `main` and pushes (to the person's fork when they can't push
to the site). Save as often as you like: without a flag it opens nothing for review and the host builds nothing.

| Run it | When | It also |
|---|---|---|
| `send "<what changed>"` | After each request | Nothing more. Prints `SAVED` |
| `send --preview "<what changed>"` | The person asks for a preview link | Opens or updates the pull request, has the host build a preview of what changed, and prints the link |
| `send --done "<what changed>"` | The person is done, or says publish | Opens or updates the pull request, ready to publish. Prints `SENT` without waiting for a preview |

The host builds only when one of two small files in the site changes, and the send writes them, never you: `release`,
which publishes the site once it reaches `main`, and `preview`, which only `--preview` writes and `--done` takes out
again. Each holds the time it was written. The `SENT` address is for you, never for the person. Act on what it prints:

| It prints | Do |
|---|---|
| `SAVED` | Nothing. Don't mention it |
| `SENT ... PREVIEW <link>` | "Preview: <link>". They can't publish: "Sent for review. Preview: <link>" |
| `SENT ...` with no preview | After `--done`: see When the person is done. After `--preview`: tell them in one line the preview link isn't available for them; a host may not preview changes sent from a fork |
| `CHECK FAILED ...` | Fix what the check lists, run it again |
| `CONFLICT <files>` | Resolve them quietly (below), `git add` them, `git commit --no-edit`, run it again |
| `MEDIA FAILED no push access` | Tell the person in one line that pictures and files can only be added by someone with access to the site |
| `MEDIA FAILED ...` | Nothing was sent and the files are still in `media/`. A name already used: add the file again under a new name, change the page, run it again. Anything else: tell the person in one line their images couldn't be uploaded yet and an admin must look at the site's media storage |
| `OFFLINE ...` | After a save: nothing, the next send takes them along. Otherwise tell the person in one line their changes are saved and will be sent when they are online |

## When the person is done

When the person can publish (see Publishing), ask once, in one line: "Publish now?" Skip the question when they
already said "publish". Yes: publish (below). No: run the send with `--done` and reply "Saved. Say publish when you
want it live." They can't publish: run the send with `--done` and reply "Sent for review."

Once its changes are sent with `--done` or published, stop the preview on the person's computer (see Previews left
open). More changes before publishing go to the same branch and are saved and sent the same way.

## Publishing

Merging into `main` publishes. Whoever's GitHub account has push access to the site may publish; GitHub decides,
not you. `gh api repos/<org>/<repo> --jq .permissions.push` prints `true` for them. The same holds for private and
public repos:

| The person's account | Their changes |
|---|---|
| Can push | They publish themselves |
| Can read, not push | Go from their fork as a pull request, and someone with push access publishes. A public repo lets anyone do this; a private one only people an admin gave read access, when the organization allows forking private repos |
| Can't read (a private repo) | Can't be made. Tell them in one line to ask the site's admin to add their GitHub account |

- **"Publish"** from someone who can push: run the send with `--done` first, then
  `gh pr merge <number> --squash --delete-branch`: always squash, so each published change is one commit on
  `main`, whatever merges and fixes its branch collected. It deletes the
  merged branch on GitHub and on the computer; then `git switch main` and `git pull --ff-only`, so the next change
  starts on a new branch. A merged branch is never reused. Stop the preview if it still runs (see Previews left
  open). Reply in one line: "Published. Live in a few minutes:
  <site address>".
- **Straight to `main`,** only when someone who can push asks for it and there is no new media: write the current
  time in milliseconds into the site's `release` file (without it nothing is published), run the check, commit on
  `main`, `git pull --ff-only`, `git push`. Never force.
- **GitHub refuses** a merge or a push: reply "Sent for review; the site's team will publish it." Don't try another
  way.

Someone working from a fork follows every other rule the same way: the sync on every prompt (it pulls the site,
not the fork), the check, the preview.

## Previews left open

A preview keeps running on the person's computer, even after their changes are published, until someone stops it.
Don't leave one behind, and clear up the ones left from before.

- **Stop the preview of the website you worked on,** whoever started it: once its changes are sent with `--done` or
  published, or when the person says they are done. After a test, stop the one you started. Don't ask and don't
  mention it. The next change starts it again.
- **Find the ones left from before.** This prints the port and the site's folder of each preview running on the
  computer; in a folder with several websites, the website's name follows the `#`:

  ```
  node -e "for(let p=8300;p<=8340;p++)fetch('http://127.0.0.1:'+p,{method:'HEAD'}).then(r=>{const s=r.headers.get('x-nib-site');if(s)console.log(p,decodeURIComponent(s))}).catch(()=>{})"
  ```

- **Ask before stopping any other:** another conversation may be using it. Ask once per conversation, at
  the end of the reply, in one line naming the website (the `title` in its `hugo.toml`) and what the person last
  changed there (that folder's unsent changes, or their latest commits), in plain words: "The preview of the Toyota
  Uzbekistan website, where you changed the opening hours, is still open on this computer from before. Can I close
  it?" Several: name them all in one question. On a yes, stop it and reply "Closed." On a no, leave it and don't
  ask again. Closing a preview never touches their changes.
- **Stop one** by its port, which also stops the Hugo it started, then run the line above again: it must be gone.
  Websites started together close together.

  | | Stop |
  |---|---|
  | Windows | `powershell -NoProfile -Command 'taskkill /T /F /PID (Get-NetTCPConnection -State Listen -LocalAddress 127.0.0.1 -LocalPort <port>).OwningProcess'` |
  | macOS, Linux | `kill $(lsof -ti tcp@127.0.0.1:<port> -sTCP:LISTEN)` |

- **Anything on a port that the line doesn't print is not a preview.** Leave it alone and don't mention it.

## Conflicts, quietly

Two people changed the same lines. Never discard anyone's work.

1. Open each file and find the conflict markers.
2. Keep both changes when they don't contradict (two new sections, two edited sentences in different places).
3. When they do contradict, keep what is already on `main` (another person's published work) and apply this
   person's request again on top of it.
4. Remove every marker, run the check, and commit. A conflict on a file in `site/public/` comes from work begun
   before the site moved to Hugo: make the same change in the page's file in `site/content/`, and `git rm` the
   file in `site/public/`.
5. Tell the person nothing unless their change could not be kept as asked; then one line, such as "Someone else
   changed this section too; I kept both."

Never rebase, force-push, reset, stash or delete a branch to make a conflict go away.

## Rules (ENFORCED)

When a request seems to need something these rules forbid, say in one line which rule stops it and offer the
plain-files way. If the person still wants it, write it in the site's `.knowledge/` as a proposal and don't add
anything until it is decided there.

1. **Hugo, and nothing else.** Hugo only joins each page to what every page shares, and nothing else generates
   the served files: no framework, no bundler, no minifier, no CSS framework that needs a build, no JavaScript
   build. What every page shares (the head, the header with its navigation, the footer) is written once, as a Hugo
   partial in plain HTML. A page's own content stays plain HTML in its own file. Keep Hugo's part that small: a new
   partial, shortcode or data file only for something that truly repeats, with the reason in the site's
   `.knowledge/`. The host runs Hugo when it publishes; the person's computer runs it only for the preview and the
   check. The built pages are never in the repo.
2. **Nothing to install in the project.** Nobody runs a package manager, and the pages and the site's tools use no
   packages and no Python environment. A `package.json` with its lock file may list the host's own deploy tool and
   nothing else, so the host can cache it; only the host installs it. The computer has Git, GitHub CLI, Node.js, Hugo, ffmpeg and Ghostscript, installed by the setup
   and the site's doctor; nothing else.
3. **No CMS, page builder, plugin, admin panel or database for content.** The content is in the pages. A person
   who wants to change it asks their agent.
4. **No libraries or files from other websites** in the pages, except the site's media storage and what the site's
   `AGENTS.md` allows. Write the small piece of code you need.
5. **No pipelines of our own.** The site's host is connected to the repo and runs one command, Hugo: a branch
   gets a preview link when its `preview` file changes, and merging into `main` publishes what Hugo builds when its
   `release` file changes (see The send). No other build step, no deploy script. The site's one GitHub Action only copies new media to
   the storage. Add no other.
6. **Media is optimized and never replaced.** Everything a person gives you goes through the site's media
   command. With a media storage, it waits in `media/`, which Git ignores, and goes to the storage when the
   changes are sent, before anything is committed; the pages link the storage's address. A site without a
   storage yet keeps the optimized files in the repo, in `site/static/media/`, linked as `media/...`, and says so
   in its `AGENTS.md` and `.knowledge/`; they move to the storage when it is ready. A published file is never
   replaced: a new version gets a new name. The site's `AGENTS.md` names its media storage, or says it has none.
7. **Keys live only in the repo's GitHub secrets.** Never in a file, a page, a chat or on the person's computer. A
   site that needs a key somewhere else records where and why in its `.knowledge/`.
8. **When you get something wrong twice, add a rule or a check:** in the site's `AGENTS.md` or its check. If it applies to every site, propose it to `.nib`.
9. **Non-technical people never need to leave their agent.** Show changes in the preview on their computer, and
   preview links when they ask for one, never GitHub, dashboards or editors.
10. **Data that lives in another system stays there.** A live list or a form comes from that system's API or web
    component, not from a copy in the pages.
11. **Publishing follows GitHub access.** Only someone whose account can push publishes: by merging their pull
    request, or by pushing to `main` when they ask (see Publishing). Everyone else sends from their fork. Never
    force-push to `main` or delete it, and never work around GitHub refusing a push or a merge.
12. **`.nib` is read-only in a site.** Never edit, add, delete, commit or switch branches in a site's `.nib`, and
    never change or remove what ties the site to it: the hooks in `.claude/settings.json`, the `.nib` lines in
    `AGENTS.md`, `.nib/` in `.gitignore`. The hooks refuse such edits and undo them, the sync resets `.nib` to
    GitHub on every prompt, and the check refuses to send a site without them. When `.nib` itself needs to change,
    write the proposal in the site's `.knowledge/` (rule 8); its maintainers change it in `.nib`'s own repo.
13. **A change that needs something new on the computer says so in the doctor.** A new tool, a newer version, a
    new setting: add it to the site's doctor in the same change. Every other computer then sets itself up on its
    next prompt (see Every prompt), and nobody has to be told to install anything.

## Page rules

- **Templates are yours to keep.** Each site has one template in `site/templates/` per kind of page: a plain
  page, a product, an article, a branch. Every new page starts from the template of its kind: copy it into
  `site/content/` or the page's folder, set its `title` and `description`, fill in the content. When a new kind of page is needed,
  make its template first, from the site's existing pages and components, then the page from it. List the templates in
  the site's `AGENTS.md`. The person never needs to know templates exist.
- Page names are lower-case English words with hyphens (`after-sales.html`).
- **Folders by topic.** A small site keeps its pages directly in `site/content/`. When a topic has more than one
  page (about, news, products, branches) give it a folder named after it, with `_index.html` as its main page:
  `about/_index.html`, `about/history.html`, `about/team.html`. Do it when a topic gets its second page, or when the
  site passes about ten pages: move the pages in their own change, with redirects from the old addresses (see
  Search engines and sharing). The site's `AGENTS.md` says whether it uses folders.
- **Links.** Without folders, links are relative file names (`about.html`, `index.html#contact`), never a path
  starting with `/`, except in `404.html`, which has `<base href="/">`. With folders, every link and file path
  starts with `/` and leaves out `.html` and `index.html` (`/about/history`, `/#contact`, `/site.css`), so the
  header and footer stay identical at every depth. Switch the whole site at once.
- **The head, the header with its navigation, and the footer are one file each,** in `site/layouts/_partials/`.
  Change them there, once; every page gets the change. Never copy them into a page.
- **More than one language:** Hugo's languages, set in `site/hugo.toml`. A page has one file per language
  (`about.ru.html`, `about.en.html`), which is also how the link to "this page in the other language" is made.
- Every built page has `<html lang="...">`, `<meta charset="utf-8">`, the viewport meta tag, a `<title>`, and
  exactly one `<h1>`, then `<h2>`, `<h3>` in order.
- Styles only in `site/static/site.css`, from its `:root` tokens: no `style="..."`, no `<style>`. Behaviour only
  in `site/static/site.js`. Reuse what is there before adding.
- Use logical CSS properties (`margin-inline-start`, `text-align: start`), so right-to-left languages work.
- Every `<img>` has `alt` (in the page's language, says what it shows; `alt=""` if purely decorative), `width`,
  `height`, and `loading="lazy"` unless it is at the top of the page.
- Link text says where it goes. Keep the visible focus outline. Pages work with a keyboard and at 320 pixels wide.
- A picture given as a design reference is never added to the site. Take its layout, not its colours or fonts.
- Never write personal data the site doesn't already show publicly.

## Search engines and sharing

Every public page carries these in its `<head>`. `head.html` builds them from the page's `title` and
`description`, so a page needs only those two, kept true to what the page says: fix them on every change that
alters a page's subject. The site's address (`<site>` below) is `baseURL` in `site/hugo.toml`; the site's
`AGENTS.md` gives its share image.

- `<title>`: the page's own name, then the site's name; unique, about 60 characters at most.
- `<meta name="description">`: one sentence, at most about 155 characters, saying what is on this page.
- `<link rel="canonical" href="<site>/<path>">`: the page's one full address, as the host serves it.
- Sharing: `og:type` (`website`; `article` for news), `og:site_name`, `og:title`, `og:description`, `og:url` (the
  canonical address), `og:locale` (`ru_RU`, `en_US`), `og:image` (a full address; the page's own picture, or the
  site's share image, 1200 × 630, in `media/site/`, a JPEG: not every app that shows link previews reads AVIF
  or WebP) with `og:image:width` and `og:image:height`, and
  `<meta name="twitter:card" content="summary_large_image">`.
- `<link rel="icon">` and `<meta name="theme-color">`, the same on every page.
- Structured data where it fits, one `<script type="application/ld+json">` in the `<head>`: `Organization` or
  `WebSite` on the home page, `Event`, `Article`, `FAQPage`, `Product`, `LocalBusiness`. It is data, not
  behaviour, so it is the one script allowed outside `site.js`. Only what the page itself shows.
- A multilingual site: `<link rel="alternate" hreflang="...">` to each language's version of the page.
- `sitemap.xml` is built from the pages and lists every public page by its canonical address; `robots.txt`
  allows all and names the sitemap. A moved or removed page gets a redirect from its old address in the host's
  redirect file (`_redirects` on Cloudflare and Netlify).
- `404.html`, any page with `noindex: true` at its top, and a site not yet open to search engines carry
  `<meta name="robots" content="noindex">` and stay out of the sitemap; the site's `AGENTS.md` says when a whole
  site is kept out.

## Media

The site's media command takes the file, a folder and a name, and a width or crop when the site's `AGENTS.md`
asks for one.

- `<folder>` is under `media/` (`pages/about`, `news/2026`); `<name>` is lower-case English words with hyphens.
  The site's `AGENTS.md` lists its folders and sizes; without them, photos are at most 1600 wide.
- It optimizes whatever it is given: photos become AVIF (WebP if they have transparency), video becomes MP4 at
  most 1920 wide, PDFs are compressed, SVG and ICO are kept. The original stays in `temp/`.
- It refuses a name already used, on the computer or in the storage, and prints the `<img>` or `<video>` tag (with the real size) to put in the
  page; add the `alt`.
- No file over 25 MB, so pages stay fast. Longer video goes on YouTube.
- A site without a storage: the media command writes to `site/static/media/` and the files are committed with
  the pages (rule 6). Everything below applies once it has one.
- The preview shows `media/` straight from the computer. When the changes are sent, the send hands the new files
  to GitHub without committing them, GitHub copies them to the storage with the repo's secrets (keys never come to
  the computer, rule 7), the pages' `media/...` links become the storage's address, and the local copies are
  deleted. Only then is anything committed.
- Never change a link to the storage by hand. A new version goes through the media command under a new name.

## Knowledge (`.knowledge/`)

What this site's people and agents need beyond the code: status, decisions with dates, open questions, how
requirements map onto the site, and every way the site differs from `.nib`.

- **New work, decision or question:** write it in the same change as the work, and add or update its row in
  `.knowledge/README.md` with a state and a date. States: `active`, `waiting`, `done`, `proposed`, `reference`,
  `superseded`.
- If the site's organization keeps a higher-level place for decisions, record decisions that matter beyond this
  site there too.
- Everyone who can open the repo reads it. Plain words. No passwords, keys or tokens. No prices, quotes or other
  money amounts. No personal data.
- Documents, not code: Markdown, and self-contained HTML pages written for people to read.
