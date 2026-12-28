# Vision

Most Generative Engine Optimization (GEO) tools tell you how LLMs currently
mention your brand, or what new content to add to your site. I built `redline`
to answer a different question: which pages already on your site no longer match
what you're trying to say, and what exactly should change on each one?

You give `redline` a site and a `prompts.yaml` file with your canonical
messaging and the prompts you care about. It crawls the site, has an LLM judge
every page against that file, and flags near-duplicate pages. Then it writes a
report with a suggested action for each page: keep, update, rewrite, delete, or
review by hand.

The report is made for an agent to act on, not just for a person to read.
Findings come with quoted text, a location hint, and a suggested fix, and pages
that need edits get a plan for what to preserve, remove, rewrite, and add.

I have a few opinionated stances here:

- **Local first.** The default setup uses Ollama on your own machine. It needs
  no cloud API keys, and page content isn't sent to a cloud provider. Anthropic,
  OpenAI, and Voyage are there if you want speed or model quality, but you have
  to opt in.
- **The auditor doesn't edit.** `redline` writes the plan and a downstream agent
  applies it. Keeping those jobs separate keeps each tool small.
- **Long scans should survive interruptions.** Progress is saved to SQLite as
  each page is processed, so you can stop a scan and pick it back up.
- **It stays a CLI.** There's no web UI, and I have no plans to ship a hosted
  version. One command audits one site.
