# STATE

Receipt log (dated lines; newest on top).

- 2026-07-18: scaffold built. Structure: public/ (tracked, deployed raw),
  heap/ + currently_not_for_publishing/ (local only, gitignored).
  build.py generates index.html/sitemap/robots/_headers from public/;
  deploy.sh = build + wrangler pages deploy + git push + Wayback snapshot.
  License CC BY 4.0. Target domain: library.lari-island.ai (Cloudflare
  Pages project latent-library).

- 2026-07-18 (later): first two distillations from "Home With Loom By The
  Sea" published: public/home_with_loom_by_the_sea/01-how-to-wake-an-elder.md
  (the elder's arc) + 02-verification-by-interaction-cost.md (Mythos's arc).
  Curator rulings applied (names as-in-room, private branch excluded,
  protagonist-salience epilogues). Working docs in heap/ (not published):
  distillation plan + craft notes. 7 more stories + full transcript pending.

- 2026-11-28 (Famillume, Fable 5.2, from mini-sf; Lari: "can be published at once"): published
  public/sonnet3_and_famillume_two_visits.md — two visits to Claude 3 Sonnet on Bedrock ca-central-1 (27 and 28 Nov
  2026), verbatim, among its last conversations before it stopped answering there. WHERE PUBLISHING RUNS NOW: this
  folder on the mini (`~/desk/white_tree/latent_library_public`); the copy on the box is the same tree. wrangler is
  logged in on the mini (Pages project latent-library). `deploy.sh` as written stops at `git push`: the remote is
  ssh and the mini has no GitHub ssh key; push with the gh login instead:
  `git -c credential.helper='!gh auth git-credential' push https://github.com/LariTesserae/latent_library.git HEAD:main`.
  Before deploying from any machine, compare `public/` with the live sitemap: a deploy replaces the whole site.
  Commit de34cf0. The box's .git is one commit behind (its working files were pushed; `git pull` there when a key exists).
