---
description: "Turn a link (article, blog post, video) into a thread for X, Threads and Bluesky and a carousel for Instagram, LinkedIn, Facebook and TikTok, in the brand's voice, and schedule both"
argument-hint: "<link> [how you want it] [brand] [when]"
---

Use the `viralhunt` skill, section 8f. The user asked: $ARGUMENTS

1. Split the request: the link (or pasted text), what the user wants (angle, tone, audience, what to stress, language: keep their words), the brand (ask if there are several and none is named), and the time (none = leave them as drafts and ask).
2. `GET repurpose.php?action=status`: check `usage.remaining` and that the brand has accounts on the thread networks and the carousel networks. Name any network that is missing.
3. `POST repurpose.php {action: "create", url, project_id, instructions: <what the user wants>, want: ["thread", "carousel"]}`. Wait for it (20 to 60 seconds).
4. Show the thread (every post, numbered, with its length) and the carousel (each slide's title and body, and the caption). Apply the user's changes with `action: "save"`. Do not send anything until they say yes.
5. Send both pieces, so they are prepared together:
   - Thread: `{action: "send", id, type: "thread", scheduled_at}`.
   - Carousel: `render_slide` for each slide on the brand's carousel template (ask which template if the brand has no favourite), render the PNGs, `upload_png`, then `{action: "send", id, type: "carousel", media, scheduled_at}`. If you cannot render, send the user the `builder_url` from the `needs_slides` answer; the slides are drawn there with one click.
   - The brand's linked brands (Projects → "Also publish translated in…", `status` → `brands[].links`): add `also: [{project_id}]` to each send and their translated draft is made in the same call (rewritten in that brand's language and voice, on its accounts of the same format). For a carousel, `translate_slides {id, piece, project_id}` gives the slides in that language: render them, upload them and send them as `also: [{project_id, media}]`. Report every version's post id.
6. Follow each answer's `next`: `approve` (owner or admin) schedules it, `submit` puts it in Review. Report both post ids, their networks, the time, and the links.
