# aionbuilt.com

The Aion Innovations LLC site — a single static page at `index.html` with no
build step and no dependencies. Open it in a browser to preview; there is
nothing to install.

## Editing

The page is `index.html`. Each section is marked with a comment.

- **Work:** the lead project is the full-width `feature` block, two sit in
  `pair` below it with inline SVG illustrations, and one closes as a `slim` row.
- **Teaching:** four cards. Three play clips from `media/`, recorded from the
  lessons themselves (MP4 plus a JPG shown before playback). Two link to their
  repos; swap in the live demo URLs if you prefer.
- **Projects:** two bar charts and a list of every public project. The counts
  are typed into the page, so update them by hand when projects are added:
  `--n` sets each bar's length, and the total and the hover text sit beside it.
  Private projects are counted but never named.
- **LinkedIn:** there is a `TODO` in the footer where the link belongs.
- **Colors and fonts:** CSS custom properties at the top of the `<style>` block.
  The site is dark for everyone. The accent is also written directly into a few
  SVG shapes, `favicon.svg`, and the two PNGs, so search for `#f2b140` when
  changing it.
- **Motion:** the drawings are inline SVG animated with CSS. The "Pause motion"
  buttons stop everything. Motion starts on for everyone, including
  visitors whose device asks for reduced motion.

`fonts/` holds self-hosted, openly licensed (SIL OFL) typefaces. `og.png` is the
preview shown when the link is shared; replace it if the headline changes.

## Deploying

`.github/workflows/deploy-pages.yml` publishes the repo root on every push to
`main`. To turn it on:

1. **Settings → Pages → Source: GitHub Actions**
2. **Settings → Pages → Custom domain:** `aionbuilt.com` (the `CNAME` file
   already sets this; the field should populate itself)
3. Add these records in the Cloudflare dashboard, both set to **DNS only** —
   the grey cloud, not the orange one:

   | Type  | Name             | Target                |
   |-------|------------------|-----------------------|
   | CNAME | `aionbuilt.com`  | `mmorrisj.github.io`  |
   | CNAME | `www`            | `mmorrisj.github.io`  |

4. Wait for the certificate, then tick **Enforce HTTPS**.

GitHub provisions HTTPS through Let's Encrypt, which requires seeing the request
reach its own servers. With Cloudflare's proxy enabled the challenge fails
silently and "Enforce HTTPS" stays greyed out. Leave the records on DNS only.

This repo must stay **public** for Pages to serve it on a free account.

## Email

Pages serves static files only — it cannot receive or send mail, so
`hello@aionbuilt.com` needs to come from somewhere else.

Use **Cloudflare Email Routing** (free): in the Cloudflare dashboard, pick the
domain, open **Email → Email Routing**, and add a rule forwarding
`hello@aionbuilt.com` to your personal inbox. It writes the required MX records
itself. Verify the destination address when the confirmation mail arrives, or
the route stays inactive.

That covers receiving. To *send* from the address, add it to Gmail as a send-as
account — which needs an SMTP relay, either Google Workspace (~$7/user/mo) or
the existing Bluehost account, whose cPanel provides SMTP credentials.

Forwarding alone is fine to start; replies just come from your personal address.
