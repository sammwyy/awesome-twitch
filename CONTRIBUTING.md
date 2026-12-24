# Contributing to Awesome Twitch

We curate tools that help people stream, watch, moderate or build for Twitch.
The best submissions explain **what someone can do with this tool that they
can't already do as easily with a listed alternative**.

## Fixing an existing entry

Edit the existing line and explain what changed. For pricing, licensing or
feature changes, link to a source we can check. Keep unrelated features and
new products out of the correction. You can skip the new-tool questions.

## Proposing a tool

1. **Check for overlap.** Search the [list](README.md) and open and closed
   pull requests by name, domain and task. If a similar tool is listed, name
   it and explain the practical difference. For example, local transcription
   can help streamers who cannot send audio to a cloud service. A different
   brand of resizer exporting the same emote sizes is unlikely to qualify.
2. **Show the Twitch use case.** Describe a specific task, such as entering a
   giveaway from Twitch chat or sending closed captions through OBS. A generic
   editor with a Twitch landing page is not enough.
3. **Try the workflow.** Tell us what you tested, on which platform, and what
   happened. Include steps we can reproduce, a public demo, sample output or
   relevant documentation. Be clear about anything you couldn't verify.
4. **Disclose your relationship.** If you built the tool, work for the
   company or benefit from the listing, say so in the PR. Submitting your own
   project is welcome. Advertising copy and link building are not.

## Costs, permissions and privacy

Paid tools are welcome. Tell us what a streamer needs to use the feature
you describe, not just whether they can open the website for free.

- Note accounts, subscriptions, trials, credits, watermarks and restrictions
  on monetized streams. Link to the relevant terms or pricing in the PR.
- Explain any Twitch or browser permissions, manual installation steps and
  access to OBS WebSocket. Link to official releases or source code when available.
- Say whether audio, video or chat leaves the device, and flag storage or
  model training that users should know about.
- Never include tokens, stream keys, private overlay URLs or other credentials
  in a PR or demo. We won't recommend tools that require disabling security
  protections or ignoring installation warnings.

## Writing the entry

Keep each PR focused on one tool or correction. Use English, insert the entry
alphabetically under the best matching heading and leave unrelated lines alone.

- **Widgets** are OBS browser sources. **OBS Plugins** are installed in OBS.
  Put libraries and SDKs in **Development**. Use **Misc Tools** only when no
  other category fits.
- Link directly to the tool, documentation or repository. No tracking parameters,
  affiliate links, referral codes, URL shorteners or campaign pages.
- Use one Markdown bullet with a short, factual description. Mention important
  limitations in the entry itself. Leave the full feature list and evidence
  in the PR. Avoid slogans, rankings and calls to action.

Example format:

```markdown
- [Example Overlay](https://example.org/overlay) Displays Twitch polls in an OBS browser source. Requires a Twitch account.
```

## Review

We may use AI to help compare submissions, check documentation and draft
feedback. Maintainers make the final decision and may edit an entry for
clarity or consistency. If a review misses something, please share a
correction with a source in the PR.
