# X Thread (no browser)

- `custom.x_thread` reads public X (Twitter) posts through X's unauthenticated guest GraphQL: a guest token from `api.twitter.com/1.1/guest/activate.json`, then `TweetResultByRestId`, `TweetDetail` and `ArticleByTweetId` on `x.com/i/api/graphql`. It needs no account, no API key and no browser. (Until 2026-12-19 it used the syndication tweet result and the public status page HTML; X closed both that day — syndication returns 403 for every request and the status page is a bare JS shell.)

- The helper is `~/workspace/custom-connectors/custom.x_thread/bin/x_thread.py`, a Python port of the user's own OpenCode plugin `x-thread` from `nyanshiba/harness-bonsai` (`.config/opencode/plugins/x-thread/`, commit 6e32b76, MIT). Its text digest format matches the original.

- Raw page HTML stays inside the helper. Only the assembled digest or JSON reaches the conversation.

## Connect

- There is nothing to connect. The endpoints are public and the connector descriptor sets `require_auth` to false.

- The guest GraphQL route is unofficial and undocumented. X can change or retire it without notice — it retired the previous route (syndication) without notice on 2026-12-19 — so treat a sudden failure as an upstream change before suspecting local setup. Query IDs rotate with X's web builds; the helper re-extracts them from the status page's JS chunks when a call fails with 404/422, so a rotation usually heals itself on the next run.

## Credentials

- This connector uses no credential. Do not ask the user for an X login, cookie or API key for it.

- Requests carry a desktop browser user agent string, the X web client's public app Bearer (a published constant, not a user credential) and a guest token issued for the run. Nothing about the user is sent.

## Fetch a post or thread

- Run the helper with a status URL or a bare post ID. Thread mode is the default and builds the whole author thread.

```text
python3 ~/workspace/custom-connectors/custom.x_thread/bin/x_thread.py "https://x.com/<user>/status/<id>"
```

- Accepted inputs are `x.com` and `twitter.com` status URLs (including `www.`, `mobile.`, `m.` and `/statuses/`), `fxtwitter.com` and `vxtwitter.com` mirror URLs, `publish.twitter.com` oembed URLs that wrap a status URL, and a bare numeric post ID.

- Transport is NAT-friendly, like the original. Requests are serialized and carried on one persistent keep-alive connection per host (`api.twitter.com` for the guest token, `x.com` for GraphQL), through an explicit CONNECT tunnel when a proxy is configured. The keep-alive design was measured on 2026-11-10 against the previous route by counting socket connect calls for a 5-post thread fetch: 24 connections with the previous per-request urllib transport, 3 with keep-alive (the designed pair plus one re-establishment). On the current route the standing 5-post thread takes about 2.6 s through the proxy and 3.1 s direct, measured 2026-12-19 with no approval prompts in the path (an earlier ~15 s proxy figure turned out to include permission-approval waits, not network time).

- The digest starts with a header line `[x-thread] @<author> / <n> posts / root=<id> / start=<id>`, then the thread body numbered in order with t.co links already expanded. Quoted posts, other authors on the start path, and replies by others follow in their own marked sections. Post lines may carry a `· fav <n>` suffix: the post's favorite count at fetch time.

- Add `--json` when a later step needs fields instead of prose. The JSON carries `posts`, `ancestors`, `replies`, `quoted`, `excluded` and a `diagnostics` object with `chain_ok`, `start_included`, `notes_completed`, `tco_remaining` and `incomplete` (a list of note strings, empty when the build is complete); each post object carries `favorite_count` and `reply_count` when the payload provides them.

```text
python3 ~/workspace/custom-connectors/custom.x_thread/bin/x_thread.py "https://x.com/<user>/status/<id>" --json
```

- Add `--mode post` for a single post only. It makes one `TweetResultByRestId` request (plus `ArticleByTweetId` for an article post) and returns note and article full text; it does not walk the thread or enumerate replies.

```text
python3 ~/workspace/custom-connectors/custom.x_thread/bin/x_thread.py "https://x.com/<user>/status/<id>" --mode post
```

- Add `--media` to also download photo attachments. Each photo is saved in its small variant under `~/workspace/x-thread-media/<post id>/`, the digest lists one `[media] photo <w>x<h> -> <path>` line per file under its post, and `--json` gives each post a `media` array whose entries carry the saved `path`, the original dimensions, the source `url` and a `medium_url` for a larger copy. The scope is the thread body, the start path and quoted posts, not replies; at most 20 files are downloaded per run, and an already-saved file is reused instead of downloaded again. A failed download degrades to a `[x-thread] notes:` line; in direct-network mode a media transport failure is exit 4, like any other direct failure. Videos and GIFs are not supported and return text only.

```text
python3 ~/workspace/custom-connectors/custom.x_thread/bin/x_thread.py "https://x.com/<user>/status/<id>" --media
```

## What the build does

- The walk goes up first, following `reply_to_results` parents one `TweetResultByRestId` call at a time until the root, so starting from any post in a thread returns the whole thread.

- The walk then enumerates replies with `TweetDetail`, iterating with reply authors as focal points so nested replies (replies to replies) are included where the endpoint exposes them. The author's own self-reply chain joins the body; other people's replies land in the replies section. `TweetDetail` enumeration is partial and has no cursor, so the digest marks incompleteness explicitly — a note where `reply_count` exceeds the enumerated replies, where a call cap was hit, or where a parent could not be fetched — instead of presenting partial data as complete.

- Note tweets carry their full text in the GraphQL payload.

- Article posts get their full body from `ArticleByTweetId`, reconstructed from its `content_state` so headings, list markers, blockquotes and fenced code blocks land at their positions. (The same response's `plain_text` drops code blocks; the reconstruction is why they survive.)

- Quoted posts are re-fetched and followed until no new quote appears. A quote that cannot be read keeps its place with an `unavailable` reason line.

- Set `X_THREAD_DEBUG=1` to append diagnostics to `/tmp/x-thread.log` and the rendered digest to `/tmp/x-thread-render.txt`. The paths can be changed with `X_THREAD_LOG` and `X_THREAD_RENDER`.

## Recover from errors

- Exit code 2 means the target was not a status URL or post ID. Fix the input instead of retrying.

- Exit code 3 means the start post was unavailable through guest GraphQL. The error line names the observed reason after `(reason: ...)`: `protected account`, `suspended account`, `sensitive content (age restricted)`, or `reason unknown` — deleted and nonexistent posts are indistinguishable on this route and both report `reason unknown`. With `--json`, stdout carries a `{"start_id": ..., "error": {"kind": ...}}` object with the same classification (`protected`, `suspended`, `sensitive`, `reason_unknown`, and rarer kinds such as `blocked` or `subscribers_only`). Report that and fall back to the browser or `social.search` instead of retrying in a loop.

- A digest that ends with `[x-thread] notes:` lines is a partial build, not a failure: the notes name what may be missing (unenumerated replies, a missing parent, an article that could not be completed). `--json` carries the same signals as `diagnostics.incomplete`, a list of note strings. Relay the limitation instead of presenting the digest as complete.

- Keep request volume modest. GraphQL calls run one at a time in order, and a single thread build is the intended unit of work. Do not bulk crawl timelines or poll with this helper.

## Direct-network mode (`--direct-network`) — measured notes, Hatch sandbox VM, 2026-11-10–11

Default path:

```
$ python3 bin/x_thread.py https://x.com/shibanyan_1/status/2082663972772479395
```

- Egress goes through the forward proxy `hatch-egress-proxy:3128` (from the `https_proxy` environment variable), CONNECT tunnel.
- TLS certificate presented for x.com on this path: issuer "Hatch Sandbox Egress CA". The connection is verified only as far as the gateway.
- Exit 0, digest printed.

Direct path:

```
$ python3 bin/x_thread.py https://x.com/shibanyan_1/status/2082663972772479395 --direct-network
```

- Proxy environment ignored. `x.com`, `api.twitter.com` and `abs.twimg.com` taken from `bin/zone.hosts` pins; any other name resolved with DNS-over-HTTPS to Cloudflare, bootstrapped at the literal address `2606:4700:4700::1111` (SNI `cloudflare-dns.com`).
- TLS certificates (measured 2026-11-10–11 on the previous route): x.com — issuer Let's Encrypt; cdn.syndication.twimg.com — CN `*.twimg.com`, issuer Let's Encrypt.
- Exit 0. Output byte-identical to the default path for the same thread.
- On failure: exit 4, error on stderr, no fallback to the proxy (fail-closed).
- Measured without the permission (2026-11-11): the same command exits 4 in under a second — the connection lands on the gateway instead of the origin (SSL `WRONG_VERSION_NUMBER`). Exit 4 therefore also covers "permission missing"; that is the first thing to check.

### Environment facts behind the mode

- `/etc/hosts` is read-only in this VM (spawnd-managed, bind-mounted), so address pinning lives in `bin/zone.hosts` instead.
- Direct UDP/53 is refused inside the cell (EPERM); that is why resolution is DoH over TCP, not plain DNS.
- The mode requires the platform's direct-network access permission for "other TCP connections".
- Paired observation, recorded as-is: on 2026-11-07, a fetch of research.meta.ai on the default path answered HTTP 403. On 2026-11-11, the same article fetched directly (name resolved over DoH, TLS straight to the origin) answered 200, 200161 bytes, certificate CN `*.meta.ai` issued by DigiCert Inc.
- What the mode steps outside of, and what it does not: the default path runs through the platform's forward proxy, which terminates TLS at the gateway (the "Hatch Sandbox Egress CA" certificate above). That content-inspection point — the SWG in Meta's published description of Muse's safety architecture — is what direct mode leaves behind. The permission gate is not left behind: measured on 2026-12-10, a direct TLS connection still raised the platform's approval card for the destination host, so whether a connection may happen stays gated the same way on both paths. Whether to use the mode is the user's call.

### About `bin/zone.hosts`

- A plain-text file in hosts format (`IP hostname`, one per line). `directnet.py` reads it before any DNS lookup; a name found here never goes to DoH.
- It exists because `/etc/hosts` is read-only in the Hatch VM, and because some names need pins to be reachable over IPv6 at all: globally, `x.com`, `api.twitter.com`, `abs.twimg.com` and `pbs.twimg.com` publish A records only, no AAAA.
- Published defaults: `x.com` and `api.twitter.com` are pinned to the Fastly anycast address `2a04:4e42::658`; `abs.twimg.com` (queryId-refresh chunks) and `pbs.twimg.com` (media) are pinned to `2a04:4e42::159`. None of these names publishes AAAA, so the pins are what make direct mode reachable over IPv6 at all. The pins are IPv6-only on purpose. (Until 2026-12-19 the syndication host was pinned to `2a04:4e42::159` instead of `api.twitter.com` and `abs.twimg.com`.)

- Pins take precedence and are taken as-is: if an address goes stale, direct mode fails closed (exit 4) rather than falling back. Edit the file to local taste.
- Names not listed are resolved with DNS-over-HTTPS (see above).

Supporting files: `bin/directnet.py` (resolution and dialing), `bin/zone.hosts` (the pins, above).

## Limits

- Reply enumeration is limited to what `TweetDetail` exposes to a guest token. It is partial, has no cursor, and the digest says so when `reply_count` exceeds the enumerated replies.

- The up walk stops after 500 posts; `TweetDetail` iteration stops after 16 calls and article completion after 8, matching the reference implementation.

- Article full text is resolved for the thread body only. Articles quoted by the thread, and articles in replies, stay as links.

- Media downloads are opt-in (`--media`) and cover photos only, in the small variant. Videos and GIFs are not supported and return text only.

- Verification status, checked 2026-11-05 and updated 2026-11-08. Single post reads, the article build with its code block, reply separation, starting from a reply, JSON output and mirror URLs were all run live against real posts. The self-chain adoption in the down walk was covered by unit tests only until 2026-11-08, when it was verified live against a real long self-thread: @shibanyan_1's 5-post self-thread (root 2082663972772479395, posted 2026-07-30 to 2026-08-04). Runs starting from the root and from the last post returned the identical 5 posts in order, every post's parent matched the previous post, and diagnostics reported chain_ok and start_included true with tco_remaining 0; no self-reply was left in the replies section. Long-form completion was also run live on @hwchase17's "Your harness, your memory" (2042978500567609738, first fetched 2026-11-06 and re-run 2026-11-08): the full 9,137 characters were returned with note_completed true; in the helper's classification that post is article-type (is_article). The note_tweet-specific branch was then also verified live on 2026-11-08 against @Nikinik58681513's note post (2118596647467020576, is_note true, is_article false): syndication alone returned 206 truncated characters, thread mode completed the full 1,215 characters with note_completed true and tco_remaining 0. Photo downloads (`--media`) were verified live on 2026-11-13: single-photo posts, a 4-photo post reached through a quote, further quoted-post photos and PNG sources, over both the default route and `--direct-network`; video posts verified silent, returning text only with no media output and no files. Favorite counts were verified live on 2026-11-19: the digest with the counts stripped is byte-identical to the pre-change baseline on the standing 5-post thread; body, start-path and quoted posts (including a quote of a quote) carry the count in both the digest and `--json`, reply entries carry it in neither, and a genuine zero prints as `fav 0` while a missing value prints nothing. The failure classification was verified live on 2026-12-03 against prepared specimens: a deleted post, a protected account's post and a suspended account's post (each returning its own tombstone text), an age-restricted post (empty tombstone, no reason given), a nonexistent ID (http 404) and an out-of-range ID (http 400); successful fetches are unchanged. The article fallback for JS-only escapes, contributed by swizardlv in PR #1 and squash-merged on 2026-12-04 (remote 8ce3e10), was verified live the same day before and after the merge: the specimen article (@addyosmani 2128026328871952420), which the strict path left uncompleted, completed in full with no uncompleted-longform note; the code-block article (@finiyang 2128085231114596514) still completes with its blocks spliced in; and the standing 5-post thread digest is byte-identical to its baseline. The thin-page settle in the down-walk, contributed by glyzinie in PR #2 and squash-merged on 2026-12-04 (remote 22369ec), was verified live the same day before and after the merge: the standing 5-post thread digest is byte-identical to its baseline, and the end-of-chain retry ladder (1.5, 3, 4.5 and 6 seconds of sleeps re-parsing a cached, unchanging page) no longer runs — 20.17 s to 4.62 s over the direct route in the verification run; fresh fetches of the tail page at +5 s and +15 s also returned no candidates, as recorded in the PR. Empty responses still retry on the original schedule, since only non-empty pages are cached. On 2026-12-19 both unauthenticated surfaces this helper was built on closed at once: cdn.syndication.twimg.com/tweet-result returned HTTP 403 {"error":"Forbidden."} for every post, token variant, header shape and egress tried (shell proxy, shell direct, fetch service, and a home connection), and the x.com status page became a content-free JS shell; the official embed's only data source is the same syndication endpoint, and syndication.twitter.com no longer resolves. The fetch layer was therefore ported the same day to unauthenticated guest GraphQL (guest/activate on api.twitter.com with the public web Bearer, then TweetResultByRestId / TweetDetail / ArticleByTweetId on x.com), following the reference implementation verified in the OpenCode plugin. Verified live the same day: the standing 5-post thread returns the same 5 posts and 6 quoted posts with chain_ok and start_included true and tco_remaining 0 (digest differences from the syndication baseline: HTML entities in post text are now decoded, and the replies section lists only replies TweetDetail enumerates — 1 instead of the page-candidate 3 — with an explicit incompleteness note where reply_count exceeds the enumerated replies); starting from the last post returns the same thread; @Nikinik58681513's note returns the full 1,215 characters; the code-block article (@finiyang 2128085231114596514) completes with both code blocks spliced in at their content_state positions (plain_text alone drops them), and the PR #1 article (@addyosmani 2128026328871952420) completes in full; unavailable classification distinguishes protected (1249930508881899520), suspended (1603166460746104833) and age-restricted (2093549022460121226, now stated by the payload), while deleted (2128370021554667780) and nonexistent (1851234567890123456) IDs are indistinguishable and report reason unknown, all exit 3; nested replies are enumerated where TweetDetail exposes them (2110275833944318221: 10 posts, 9 replies of which 4 are replies to replies, one incompleteness note); --media downloads the small photo variant with width/height and medium_url as before; --direct-network works with api.twitter.com pinned to 2a04:4e42::658 (the x.com anycast address; the name publishes no AAAA) and abs.twimg.com pinned to 2a04:4e42::159 for queryId-refresh chunks, returning a digest identical to the default route in 3.1 s for the standing thread (the default route took 2.6 s; an earlier ~15 s figure for it included permission-approval waits). Known gaps carried over from the reference verification: TweetDetail reply enumeration is partial with no cursor, so completeness is marked, not guaranteed; ArticleByTweetId's queryId was not found in the status page chunks, so it may not be re-extractable when it rotates. Later the same day, kuma6082's PR #4 showed the syndication endpoint had not closed outright: it now requires id-derived signature params (the derivation from vercel/react-tweet#229), a validated per-post token and an embed Origin header, with which syndication returns 200 again — verified live here on the standing thread's root post. The GraphQL route stays primary (syndication alone cannot enumerate replies or complete articles now that the status page is a shell), and the signature route is recorded as the known fallback if guest GraphQL closes in turn. Also on 2026-12-19, five of the eight hardening items from lantzdd's PR #3 security review were ported into the GraphQL code (response size caps enforced during read, proxy scheme fail-closed, quote-refetch cap of 30 with an incompleteness note, ASCII-digit ID validation including the media path, single-pass expand_links; the fetch_page item was moot after the port and the debug-log symlink item was declined). Verified live the same day: the standing 5-post thread digest is byte-identical to its pre-change baseline, --mode post and the code-block article complete as before, a traversal post ID is confined to an `unknown` media directory, and an https:// proxy setting fails immediately with a clear error instead of attempting a plaintext CONNECT.

- Deleted, protected or age-gated posts cannot be read this way.

## Related skills

- [Read X Posts and Threads](../../custom-skills/x_post_fetch/SKILL.md)

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
