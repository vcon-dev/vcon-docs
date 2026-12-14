---
description: >-
  Shows how to call a bot or another external service when a vCon gets a tag
  or finishes its chain, using the links that ship with the conserver, so a
  failing bot never holds back storage.
---

# 🤖 Sending Tagged vCons to a Bot

A bot, a ticketing system or any other service can act on a conversation once the conserver has finished with it. Two chains and three standard links do it, with no custom code. The main chain does its usual work, tags the vCon and stores it. A second chain reads the main chain's egress list, keeps the vCons the bot should see, and posts each one to the bot with the `webhook` link.

## Split the work across two chains

The main chain lists `bot_inbox` under `egress_lists`. A vCon reaches an egress list only after every link in the chain ran without halting. If a link raises, the vCon goes to the main chain's dead letter queue instead, and the bot never sees it. See [Concepts](concepts.md#chain).

The second chain reads `bot_inbox`. `jq_link` lets through only the vCons tagged `escalate:yes`, and `webhook` posts each of those to the bot.

```yaml
links:
  # transcribe_audio and summarize are defined as usual. See Standard Links.
  flag_escalation:
    module: links.check_and_tag
    options:
      OPENAI_API_KEY: "sk-..."
      tag_name: escalate
      tag_value: "yes"
      evaluation_question: "Does the customer ask for a manager?"
      source:
        analysis_type: transcript
        text_location: body.text
  only_escalations:
    module: links.jq_link
    options:
      filter: '[.attachments[]? | select((.purpose // .type) == "tags") | (.body | if type == "string" then fromjson else . end) | .[]?] | any(. == "escalate:yes")'
      forward_matches: true
  call_bot:
    module: links.webhook
    options:
      webhook-urls:
        - "https://bot.example.com/vcons"
      headers:
        Authorization: "Bearer example-token"
      timeout: 10

chains:
  main:
    ingress_lists: [incoming_calls]
    links: [transcribe_audio, summarize, flag_escalation]
    storages: [postgres]
    egress_lists: [bot_inbox]
  bot:
    ingress_lists: [bot_inbox]
    links: [only_escalations, call_bot]
```

Quote `"yes"`. YAML reads a bare `yes` as true, and the tag would become `escalate:True`.

The filter reads every attachment whose `purpose`, or legacy `type`, is `tags`. Depending on the producer, the body is a JSON array or a string holding one, so the filter decodes a string first. A dict-shaped tags body, which some adapters write, does not match. `tag_router`, below, matches both shapes.

To send every finished vCon, leave out `only_escalations`. The second chain is then `call_bot` alone.

## Keep the gate in the second chain

A link that returns `None` halts the chain, and a halted vCon skips egress and storage as well as the remaining links. Put `only_escalations` in the main chain and every vCon without the tag stops there, unstored. In the second chain, a halt means only that the bot does not get that vCon. The same holds for `sampler`, and for `tag_router` with `forward_original: false`.

## Pick vCons with tag\_router

`tag_router` can pick the vCons in the main chain instead. A key with a colon matches the tag name and value:

```yaml
links:
  route_escalations:
    module: links.tag_router
    options:
      tag_routes:
        "escalate:yes": bot_inbox
      forward_original: true
```

Add `route_escalations` to the main chain after `flag_escalation`, take `bot_inbox` out of `egress_lists`, and the second chain needs only `call_bot`. Keep `forward_original: true`. With `false`, the link halts the main chain and the vCon is not stored.

`name:value` keys need vcon-server with [pull request 252](https://github.com/vcon-dev/vcon-server/pull/252). Earlier builds match on the tag name only, so the key above matches nothing there.

The two routes differ in timing. `tag_router` pushes the UUID when it runs, so the bot can get the vCon while later links in the main chain are still working on it, or before one of them fails. The egress list fills only once every link has finished. Both happen before the main chain's storage writes finish, so a bot that reads the vCon back from storage can arrive first. It rarely needs to, since the webhook body holds the whole vCon.

## Handle bot failures

`call_bot` waits up to `timeout` seconds for each URL and raises on a connection error, a timeout or a reply outside 2xx. The vCon then goes to `DLQ:bot_inbox`. The main chain has already run every link, and its storage writes do not depend on the bot. Fix the bot, then replay the second chain alone:

```bash
curl -X POST -H "x-conserver-api-token: $TOKEN" \
  "http://localhost:8000/api/dlq/reprocess?ingress_list=bot_inbox"
```

A replay posts to every URL in `webhook-urls` again, and a replayed main chain with `tag_router` routes again, so the bot can see the same vCon twice. Key its work on the vCon `uuid`.

The timeout and the status check arrived with vcon-server pull request 252. Earlier builds waited indefinitely and treated any reply as delivered. Set `fail_on_http_error: false` to log a rejected post and move on. `conserver.link.webhook.http_errors` counts rejected posts either way. See [Troubleshooting](troubleshooting.md#the-dead-letter-queue-grows).

## Limit what reaches the bot

`webhook` sends the whole vCon: parties, dialog, transcript, analysis and attachments. No link checks for a [lawful basis](../extensions/lawful-basis.md) attachment before the vCon leaves the conserver, and the open source conserver does not evaluate one. Decide what the bot may receive, and on what basis, before you point a chain at it.

To hold back vCons that carry no lawful basis attachment, add a second gate and run the bot chain as `[only_escalations, require_lawful_basis, call_bot]`:

```yaml
links:
  require_lawful_basis:
    module: links.jq_link
    options:
      filter: 'any(.attachments[]?; (.purpose // .type) == "lawful_basis")'
```

This checks only that the attachment is present. It does not check expiry, or whether the basis grants the bot's purpose. The extension's [processing rules](../extensions/lawful-basis.md#processing-rules) list what a full check involves. Run that check in the bot or in a [custom link](creating-custom-links.md).
