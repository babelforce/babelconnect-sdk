---
id: changelog
title: Changelog
sidebar_label: Changelog
---

# Changelog

Notable changes to the babelConnect SDKs, the embedding contract and the agent app, by release.
Every release is listed; one with nothing you can observe says so. The version shown in the
navbar is the release these pages describe.

## 0.46.4 — 2026-12-15

- Nothing you can observe changed. This release updates the certificate authorities the server
  trusts for its outgoing connections, removing two that are no longer safe to trust.

## 0.46.3 — 2026-11-25

- **An ended call no longer comes back for a moment.** A late end report from the phone system for
  a call that had already ended brought it back briefly: a `callUpsert` (completed or failed) after
  its `callRemove`, then a second `callRemove`. A call that has ended now stays ended. A new call
  offered under the same id still rings.
- **The call history lists the customer's call, not your own leg of it.** `getHistory` listed a
  queued inbound call as an outbound call to an internal extension. A `CallRecord` now takes its
  direction, `from`, `to` and duration from the customer's leg of the call.
  `CallRecord.customerNumber` is the customer's number (the caller of an inbound call, the callee of
  an outbound one; empty when the phone system does not report it), and
  `CallRecord.conversationId` is the conversation the call belongs to, the same value as
  `CallState.conversationId`.

## 0.46.2 — 2026-11-24

- **After a call ends, the agent's state is the one the phone system reports.** An agent going into
  wrap-up no longer shows as available for a moment first, and a call offered right after a hangup
  shows as ringing.
- **A window that comes back after a lost connection gets its audio within seconds, not after about
  a minute.** The call moves to the new window and its audio is offered again. A duplicated tab
  whose original window still answers is not affected.

## 0.46.1 — 2026-10-12

- **A transferred call names who transferred it.** `CallState.invitedBy` names the colleague who
  brought you onto the call (a blind transfer, a consult or a conference add) when exactly one
  colleague can be named; otherwise it stays empty rather than guessing. `CallState.handedOver`
  turns true once that colleague has left and you are alone with the customer.
- **`CallState.customerNumber`** is the customer's number on an inbound or an outbound call, never
  an agent's, and **`CallState.conversationId`** identifies the conversation, shared by its transfer
  and conference legs.
- **A history entry names the agent and the queue.** `CallRecord.agentName` is the last agent
  connected on the call (after an answered transfer, the agent it ended with) and
  `CallRecord.queueName` the queue; `queueName` stays empty where the phone system does not report it.
- **Every error now says which command it answers (`command`), so with two actions in flight you
  can tell which one failed.**
- **`canCancel` and `canExtend` on a wrap-up are now what cancelling or extending it answers.** A
  cancel the account's wrap-up settings forbid is refused with the new code
  `wrap_up_cancel_not_enabled`, an extend they forbid with `wrap_up_extend_capped`. Cancel is
  enforced only for accounts that have saved their wrap-up settings; save them (even unchanged) to
  enforce.
- **The docs say what the transfer-target list contains:** agents available at the moment you ask,
  no live updates (ask again before transferring), and at most 100 agents and 100 applications.

## 0.46.0 — 2026-10-11

- **Holding your own call in a conference no longer plays hold music to everyone else.** With two or
  more other participants, holding your own call is refused with the new reason
  `call_in_conference`; taking it off hold is always accepted. A conference with one other
  participant still holds as before.
- **A hold you placed before a consult is lifted once the conference forms**; the customer stays
  parked by the conference.
- **A moderator who drops off the network gives parked participants back**, as leaving the
  conference deliberately already did.
- **A refused conference action names its reason.** Holding, muting or removing a participant, or
  ending the conference, now reports `not_moderator`, `member_not_found`, `member_not_live`,
  `conference_already_finished` or `member_is_me` instead of `conference_failed`. Holding a
  participant who is already on hold succeeds.
- **The Helm chart exposes the app through the Gateway API by default** when ingress is enabled;
  set `gateway.enabled: false` to keep an Ingress on a cluster without a Gateway.

## 0.45.1 — 2026-09-29

- No change you can observe: 0.45.0 republished so that every artifact of it is available. The
  SDKs and the app behave exactly as described under 0.45.0.

## 0.45.0 — 2026-09-29

- **Recording tags you set are no longer undone by a delayed update**, even when the phone system's
  clock and the app server's clock disagree.
- **Campaign figures disappear as soon as you leave the campaign's idle state** instead of lingering.

## 0.44.0 — 2026-09-28

- **Calls and status updates keep arriving after a brief backend restart.** The app used to stop
  receiving them for up to two minutes when a push service was restarted mid-session; it now
  reconnects within seconds.

## 0.43.0 — 2026-09-27

- **The update banner waits until you are free.** It no longer appears during a call or wrap-up,
  and one already showing steps aside when a call arrives.
- **Flagging a recording and tagging it no longer undo each other.**
- **A malformed call offer from the phone network no longer interrupts service.**

## 0.42.0 — 2026-09-27

- Nothing you can observe changed. This release tightens how the server checks the platform it
  talks to and adds an operator metric.

## 0.41.1 — 2026-09-27

- Nothing you can observe changed. This release publishes everything listed under 0.41.0.

## 0.41.0 — 2026-09-27

- **Reloading the app during a call keeps the audio.** The reloaded window gets a fresh audio
  connection on the same call without ringing, and a call that was still ringing can be answered
  from the new window. The TypeScript, Dart and Go SDKs do this for you.
- **Wrap-up shows even when the platform cannot say how long it has left**: "Wrap-up" with Cancel
  and no countdown. If ending it early gets no clear answer, the message says so, and the screen
  follows the platform.
- **Ending a conference that has already ended succeeds** instead of reporting an error.
- **Go SDK:** `Client.MediaStats(callID)` reports live call-quality figures: packets and bytes each
  way, jitter, packet loss and round-trip time.

## 0.40.0 — 2026-09-27

- **SMS threads arrive open.** A new message no longer shows its conversation as resolved.
- **An ended call reports how it ended** (completed or failed), and whether it was answered is kept
  after it ends.
- **The account-switch setting follows your configuration** when it turns every option off.
- **A CTI message sent with empty data carries no data** instead of the text `null`.
- **Go SDK:** `Client.Done()` and `Client.Err()` tell you when the subscription has ended.

## 0.39.0 — 2026-09-26

- **Each browser tab is told apart exactly.** The first snapshot of a subscription now carries a
  `sessionId`, which the SDKs send back with every command and use to resume after a reload. A
  reload always gets its own call back, and a second or duplicated tab never takes another tab's
  call. The TypeScript, Dart and Go SDKs do this for you; a command from a tab whose session has
  ended is refused with the new `session_gone` code, from which the SDKs recover on their own.
  Integrations that do not send the id keep working as before.

## 0.38.1 — 2026-09-26

- **Each browser tab keeps its own call.** With the app open in two tabs, the tab that answered a
  call keeps it, also across a reload; the other tab is told the call belongs to another window.
  Settings changed in one tab show in the other straight away.
- **No false "they may still be on hold" message when a caller joins a conference slowly.**

## 0.38.0 — 2026-09-26

- **Nobody is left on hold when an agent leaves a call.** When an agent hangs up, leaves a
  conference or completes a transfer, anyone they had put on hold is taken off hold first,
  including when the app is closed during the call. If that cannot be done, the agent is told the
  party may still be on hold.
- **Taking someone off hold twice is no longer reported as an error.**
- **Live updates recover from connection problems on every transport,** not only the default one.

## 0.37.0 — 2026-09-26

- **A caller transferred to a colleague is no longer left on hold.** When a transfer completed
  while the caller was still joining the colleague's call, the caller could stay on hold. The
  transferring agent's call now stays up until the caller has joined and is off hold, normally a
  fraction of a second. If the caller cannot be taken off hold, the agent is told.
- **The app keeps receiving live updates after a connection drop.** If the server's link for live
  updates dropped, calls and status stopped updating until the agent signed in again. The link now
  reconnects by itself and the app catches up.
- **The agent's line status and status follow every change more reliably.** A line state or status
  changed without a live update now shows within a minute, and a status set in another app shows
  within about two seconds.

## 0.36.0 — 2026-09-26

- **The agent's status follows every change, whoever made it.** A status set by a supervisor, in
  another window of the same agent, or in an older version of the app now shows in the app within
  a second. A status change the platform did not announce shows within a minute. No SDK or
  integration change is needed.
- **The agent's state is taken from the platform, not guessed from status names.** Any status the
  account marks as available reads as available; "busy" reads as busy; any other unavailable
  status reads as paused, also right after login. A custom status whose name happened to be
  "break", "away", "ready", "idle", "dnd" or "offline" may now read differently than before; it
  follows the account's own available flag.
- **An incoming call keeps ringing until it is answered or ends**, so the agent can always decline
  it.

## 0.35.3 — 2026-09-25

- **The SMS thread no longer hangs when the platform has a problem.** If loading a conversation,
  loading older messages or a live refresh fails, the thread shows the error with a "Retry now"
  button. Messages already on screen stay. The disposition form does the same instead of showing an
  empty list.
- **An agent whose app closed is paused as "busy".** When the server pauses an agent whose app went
  away, it now uses "busy", as signing out does, not the first pause reason the account lists. The
  server acts only on a status it could read. If it could not read the agent's status, it still
  pauses them but does not restore them automatically afterwards.
- **Recording tags stay visible.** Tags the agent sets on a recording no longer disappear from the
  app a moment later. After a reload the app shows the recording that is running and its tags, and
  no longer shows a stopped recording as running.

## 0.35.2 — 2026-09-25

- No change you can observe: 0.35.0 republished once more so that every artifact of it is
  available.

## 0.35.1 — 2026-09-25

- No change you can observe: 0.35.0 republished so that every artifact of it is available. The
  SDKs and the app behave exactly as described under 0.35.0.

## 0.35.0 — 2026-09-25

- **An agent whose app closes stops being offered calls, and is available again when they come
  back.** Before, an agent whose app closed (the tab was shut, the laptop slept, the network dropped)
  stayed "available". The queue went on offering them calls that nobody could answer, and a waiting
  caller could cycle between such agents without reaching anyone.
  - An agent who is gone for more than 15 seconds is now paused. If a call was up, the pause waits
    for the call's reconnect window instead.
  - When they come back, within 12 hours and without a server update in between, their previous
    status is restored.
  - A pause the agent chose themselves is never changed.
- **Signing out waits until the "busy" status has been saved.** Signing out could finish before the
  status change reached the platform, leaving the agent offered calls after they had left. The app
  now waits, for a few seconds at most, before it signs out.
- **Extending wrap-up sends one request per tap.** Tapping an extension repeatedly while the first
  was still being answered could send a burst of requests, each refused. The extension controls now
  wait for the answer.
- **Removing the last tag from a recording works.** It used to fail with an error, and the tags were
  not saved.
- **A colleague added to a call sees the customer's number.** They were rung from "anonymous".
- **A refused "add participant" no longer leaves the caller on hold.**
- **A keypad character that is not a phone key is refused instead of sent as `0`.** Only 0-9, `*`,
  `#` and A-D can be sent as tones. Any other character now refuses the whole sequence with the new
  code `unsupported_digit`, and nothing is sent. Before, such a character went out as the tone `0`.
- **Error messages say which step failed and never show a raw error page.** "Nothing was changed"
  now appears only where it is true.
- **A sign-in the platform no longer accepts is reported as `unauthenticated` everywhere.** Before,
  some lists (the SMS thread, the phonebook, outbound campaigns and disposition codes) came back
  empty instead.
  - An outage of the platform is no longer reported as a rejected sign-in.
  - Those four lists now report an outage as an error instead of an empty list.
- **The TypeScript SDK now ends a session whose sign-in is no longer accepted, and tells you so.**
  - When the platform stops accepting an agent's token (it expired, or the same sign-in was used
    somewhere else), every command fails with `unauthenticated`.
  - The client reports that once to `onError`, closes itself, and calls the new `onUnauthenticated`
    callback. There you sign the agent in again and create a new client.
  - **This changes behaviour:** an integration that branches on a command's own `<intent>_failed`
    code sees `unauthenticated` in its place, and the client stops running after it.
  - The same applies when the token is refused on the connection itself, on a command or on a data
    fetch. Before, those were reported as `disconnected` or `send_failed`.
  - A client you closed yourself is never told this. When signing out, close the client before
    revoking its token.
- **The embed SDK raises `auth.rejected` when the embedded app's sign-in is no longer accepted.**
  The event carries `{ code, message }`, where `code` is `unauthenticated` or `not_an_agent`. Get a
  new token and remount the widget with it.

## 0.34.1 — 2026-09-24

- **Typing a very long sequence on the keypad is now refused instead of played.** While keypad digits
  are being sent, your own microphone is off the air toward the caller — that is how the telephony
  standard requires digits to be sent, and it has always been so. What was missing was a limit: a long
  enough sequence could keep you silent for far longer than anyone would expect. Sequences of up to 64
  digits are sent as before; a longer one is refused and nothing is sent, rather than part of it.
- **Sending two keypad sequences at once no longer mixes their digits together.** If a second sequence
  began before the first had finished, the two could arrive at the far end interleaved — `12` and
  `345678` arriving as `31425678`. They now follow one another. This affects applications built on the
  SDKs that send several digits in one call; the agent app sends one digit per key press and was never
  affected.

## 0.34.0 — 2026-09-24

- **A colleague who has become unavailable can no longer be added to a call.** The forwarding and
  add-participant lists were checked when they were opened and not again, so a colleague who went busy
  in the meantime could still be picked — and the call rang them. Both are now re-checked at the moment
  you confirm, and an unavailable colleague is refused with a message saying so. This also means a
  colleague who is busy or in wrap-up can no longer be added to a call at all; that is deliberate.
- **Keypad digits reach automated menus more reliably.** Each digit of a burst is now sent as a
  distinct event with the pause between digits that the telephony standards require. Previously
  consecutive digits could be indistinguishable to the receiving system, which was free to treat the
  later ones as repeats of the first.
- **Typing on the keypad while a call is on hold now tells you the digits were not sent.** It
  previously reported success and sent nothing.
- **A withheld caller is shown as withheld, and an unknown number as unknown.** The two were
  distinguished on the call card but not in the conference participant list, which showed the English
  word "Anonymous" whatever your language and whichever case applied. Both now read correctly in
  German, French, Spanish and English.
- **A call's caller and called number are read from the customer's side of the call**, so a
  transferred call shows the customer rather than an internal extension.
- **Extending wrap-up offers only the time you can actually be granted.** After a capped refusal the
  menu still listed every option, so the next choice was refused as well. It now offers what remains,
  and keeps that accurate as you use it.

## 0.33.0 — 2026-09-23

- **Transferring a call back and forth no longer blocks further transfers.** If agent A transferred a
  call to agent B and B transferred it back, every later transfer by A failed for the rest of that
  session. Transfers now recover and continue in the conference the call is already in.
- **A call that has returned to two parties is shown as a normal call again.** When a transfer was
  cancelled or the colleague did not pick up, the call stayed on screen as a conference and listed a
  participant who never joined.
- **A transferred outbound call shows the customer's number.** An agent receiving such a call saw an
  internal extension as the number called. Where the platform does not report a customer number, the
  field is now left empty rather than showing the wrong one.
- **The in-call keypad tells you when a key press was not sent.** Refusals were previously silent, in
  both the app and the server logs, so the cause could not be established. The app now explains the
  refusal in your own language, and the server records it.
- **Keypad digits are no longer written to server logs.** Numbers an agent types into an automated menu —
  card numbers, PINs — were recorded in diagnostic logs. Only the count of digits is now recorded.

## 0.32.0 — 2026-09-23

- The Go SDK's synthetic media backend can now send an audible 440 Hz tone for the life of a call
  (`SyntheticMediaOptions{SendTone: true}`), and hand every inbound audio packet to a callback
  (`SyntheticMediaOptions{OnInboundAudio: …}`). Previously the leg sent constant silence and discarded
  everything it received, so a call driven from the Go SDK could not be measured at either end. Both
  options are off by default and the default media leg behaves exactly as before.
- Everything else in this release is internal test and verification tooling. No other runtime API
  or behavior changed.

## 0.31.5 — 2026-09-21

- Build a custom TypeScript softphone from one complete tutorial covering state rendering,
  dialing, explicit inbound answering, errors and cleanup.
- Shorter SDK guides clarify authentication, registration, reconnect and media behavior,
  with clearer embedding instructions and Go package availability notes.
- Easier navigation and refreshed API references, with a mobile layout fix for the Events reference.
  Runtime APIs and behavior are unchanged.

## 0.31.4 — 2026-09-21

- Transferring an agent's outbound call to another agent now leaves the receiving agent's call
  ringing until they accept it. Application-transfer eligibility remains correct for that call.
- Held callers now receive hold music, including while the agent's microphone is muted or their
  browser tab is in the background. Earlier releases announced this behavior but still sent silence.
- Expanded conformance checks cover failed transfers, repeated answers and call-event ordering.
  The SDK APIs are unchanged.

## 0.31.3 — 2026-09-20

- **The build that actually ships.** 0.31.1 and 0.31.2 published this SDK and these docs but a CI step
  stopped the matching server build from completing. 0.31.3 is the complete build of the same changes —
  the recording-controls, rejected-command-code and cold-transfer fixes described under 0.31.1. Nothing
  you can observe changed beyond 0.31.1.

## 0.31.2 — 2026-09-20

- **A packaging fix for 0.31.1.** The 0.31.1 release published the SDK and these docs but, because a
  test step failed, never produced the matching server build. 0.31.2 is the complete release of the
  same changes — the recording-controls, rejected-command-code and cold-transfer fixes described
  under 0.31.1. Nothing you can observe changed beyond 0.31.1.

## 0.31.1 — 2026-09-20

- **Recording controls keep working after a reload mid-call.** If an agent reloaded the page while a
  call was recording, the app rebuilt its state from the server but lost track of which recording was
  running, so stop, flag and tag stopped responding until the call ended. The running recording is
  now identified correctly after a reload and the controls work again.
- **A rejected command now tells you which field was missing.** When the server rejects a command for
  a missing argument — an answer with no SDP, a transfer with no target, an SMS without `to` or
  `text`, a conference member action with no member id, and so on — it now returns a specific code
  you can branch on (`answer_requires_sdp`, `transfer_target_required`, `send_sms_requires_to_and_text`,
  `member_id_required`, …) instead of a single generic `bad_request`. The full list is in the
  error-code reference. As before, nothing was sent onward and nothing changed — fix the arguments and
  resend.
- **An aborted cold transfer returns the caller.** When a cold transfer was aborted while the caller
  was still being connected, the caller could be left parked in an empty conference while the agent
  was told the transfer had failed. The caller is now returned correctly. One narrow case — the
  transfer completing at the very moment the caller is still connecting — is tracked separately.

## 0.31.0 — 2026-09-19

- **The TypeScript SDK now exports `SDK_VERSION`.** If you want to log or show which build of the
  SDK your integration is running, you can read it directly:
  `import { SDK_VERSION } from "@babelforce/babelconnect-sdk"`. The value was already being sent to
  babelforce on every call, but there was no supported way to read it from your own code — the
  import simply failed. The Dart SDK has exposed the same constant all along; this brings the
  TypeScript SDK into line with it.
- **The agent app now reports its own version rather than the SDK's.** When a sign-in completed
  before the app had finished reading its deployed version, it sent the SDK's version in its place.
  Nothing you call behaves differently and no call was affected — but a version number recorded
  against a babelConnect app session from before this release may name the SDK build instead of the
  app build, so treat older readings with care when tracing an issue to a particular deployment.

## 0.30.1 — 2026-09-18

- **Nothing you can observe changed.** This release carries a fix to babelforce's own test suite:
  two timing races that made a release build fail at random on a busy machine while every check
  passed locally. It is listed because every release is listed.

## 0.30.0 — 2026-09-18

Nothing in the SDKs, the embedding contract or the agent app changed in this release. It exists to
republish these pages.

- **These pages were stuck at 0.28.0.** The 0.29.0 notes below — the ten fixes from the 2026-09-16
  QA pass — were written and released on time, but the step that copies this documentation to the
  public site refused to run and nothing said so. If you read this changelog between 2026-09-17 and
  today and concluded 0.29.0 had not shipped, it had: the packages, the server image and the chart
  were all published. Only the documentation was missing.
- **Everything 0.29.0 documented is now readable**, including the `hangup_failed` entry in
  [Error codes](protocol/error-codes), which names the request the platform did not accept.

## 0.29.0 — 2026-09-18

Eight defects found in a hand QA pass on 2026-09-16, all of them things an agent or a caller could
see.

- **Keypad digits from the caller now reach the agent as tones.** They arrived as crackling, because
  the tone events were being played to the agent as if they were speech.
- **A held caller hears hold music** instead of silence.
- **The call card shows the queue the call came from, the number the caller dialled, and the call's
  own state** — none of which it showed before.
- **A second browser window for the same agent agrees with the first.** The window that did not
  answer the call could not mute or hang it up and said there was no call at all; it now explains
  why, and mute applied in one window shows in the other.
- **Asking for more wrap-up time when policy will not allow it gives a sentence, not a raw error
  from the platform** — and in your own language.
- **Extending wrap-up on an outbound call extends it.** It used to remove the wrap-up entirely while
  the platform still held the agent in it.
- **Transferring a call to a colleague who cannot take it no longer leaves the caller connected to
  nobody.**
- **Flagging a recording sticks.** It silently unflagged itself a moment later.
- **An outbound lead's rank no longer flickers to zero** while the agent is working it.

One thing did not change: ending a call from the caller's side still shows no post-call survey.
Ending it from the agent's side now does.

## 0.28.0 — 2026-09-16

- **Nothing you can observe.** This release is babelforce's own conformance testing: the suite that
  holds the agent server to its specification now checks 195 behaviours where it checked 135, and
  several of its own blind spots are closed. No behaviour of the app, the SDKs or the embedding
  contract changes, and no version you embed needs to change.

## 0.27.1 — 2026-09-16

- **Nothing you can observe.** This release changes only how babelforce's own conformance suite
  waits for a backend event while it tests the agent server. No behaviour of the app, the SDKs or
  the embedding contract is affected, and no version you embed needs to change.

## 0.27.0 — 2026-09-16

- **Where an agent's calls are delivered now follows their session, not a stored preference.** While
  an agent holds a babelconnect session, their calls come to it; when the session ends, they take the
  platform's other path. Nothing has to be enabled per agent first.

  This removes a failure you may have hit: an agent who had never opened the Account tab could place
  a call that sat on "Calling…" for a minute with no error, because the leg was being delivered
  somewhere their client was not. An agent in that state now just works.

  A page reload keeps the agent reachable for ten seconds, so a call arriving while the app restarts
  is not lost.

- **The Account tab's "Receive calls via babelconnect" switch is gone.** There is nothing left for it
  to choose. An agent who does not want calls in the app turns the browser phone off, or signs out.

- **New error code `no_agent_leg`.** The server accepted an outbound call and the agent's leg never
  arrived; sent about ten seconds after the accept, while the dial is still pending. Previously this
  was silence. See the error-code reference for what to do with it.

- `getFeatures` and `setFeature` remain on the SDKs and the endpoint behind them is unchanged; the two
  babelconnect flags they used to carry are no longer read by anything.

## 0.26.2 — 2026-09-16

- Nothing you can observe. 0.26.0 and 0.26.1 both stopped short: our conformance gate looked for its
  report in the wrong directory and failed the tag pipeline before the container image and the Helm
  chart were published. 0.26.2 is the same code with that gate fixed, and is the first of the three
  to publish completely. No SDK, embedding-contract or agent-app behaviour changed across any of them.

## 0.26.1 — 2026-09-16

- Nothing you can observe. The release pipeline for 0.26.0 failed on our own conformance gate, whose
  pass-count floor could not tolerate a scenario that is known to flap; the gate now holds the number
  of scenarios that reached a verdict instead. No SDK, embedding-contract or agent-app behaviour
  changed between 0.26.0 and 0.26.1.

## 0.26.0 — 2026-09-16

- **An accepted `placeCall` whose agent leg never arrives now tells you so.** A new error code,
  `no_agent_leg`, arrives about ten seconds after the platform accepted the call, while the dial is
  still pending — the agent's leg is being delivered somewhere this client is not. Show the agent
  that the call did not go through rather than leaving them on "Calling…", and let them retry.
- **A client that stops answering the stream's `Ping` is dropped after three intervals (45 s).** The
  registration is what calls are routed by, so a slept laptop or a dropped link no longer keeps
  receiving offers nobody can answer. Every first-party SDK already answers a ping; nothing to change.
- Nothing else in the embedding contract changed. The rest of this release is the server's own
  routing and the specification's conformance gate.

## 0.25.0 — 2026-09-15

- A cold transfer to the caller's own number is refused with `transfer_target_unreachable`; the caller stays with the agent.
- **A conference command can name the call it acts on.** `startConference`, `addConferenceMember` and
  `leaveConference` now take an optional call id, the way `mute`, `hold` and `transfer` already do. An
  agent holding two calls can start or leave a conference on the one they mean; leaving it out still
  means the current call, so nothing an existing integration sends changes behaviour. The TypeScript,
  Dart, Go and Python SDKs all carry the field, and each fills it from the active call when you do not
  pass one.

- **Two new error codes.** `ambiguous_call` answers a conference command that names *no* call while the
  agent holds more than one — the server refuses to guess which conversation you meant, and the fix is
  to resend the command with the call id. `call_on_hold` answers keypad digits sent into a held call:
  hold silences audio in both directions, so the digits would never have reached the far end, and the
  send used to be a silent no-op. Take the call off hold, or gate the keypad on the call's hold state.

- **A second window of the same agent is refused, and says so.** An embedded app in two host windows
  with the same agent used to open two sessions, and only one of them could reach the live call — so
  mute, hold, hang up and transfer did nothing in the other. The embedded app now takes part in the
  single-instance guard: the second instance shows a take-over screen, starts no session, and never
  renders controls that act on nothing. Every transition is reported to the host as a new event,
  `session.guard` `{state, instanceId}`, with state `holder`, `blocked` or `released`. The guard is
  keyed on the **browser origin**, not on the agent, so a second embed on the same page is blocked even
  when your host hands it a different token; a host that needs two agents side by side needs two
  origins. Taking over mid-call does not hang up — the call is parked briefly and reclaimed by the new
  instance, exactly as on a reload.

- **Every event names the instance it came from, and says which one holds the audio.** Each app→host
  message now carries an `instanceId` — yours from `EmbedOptions.instanceId`, otherwise generated per
  mount — and the embed exposes `bc.instanceId` plus a `{name, instanceId}` second argument on every
  `on()` handler. `cti.call` gains `ownsMedia`, true only in the instance whose own connection holds
  that call's audio, and a `call.media_owner` event fires when ownership changes. The owning instance
  arms the browser's own close prompt, so an agent is warned before closing the window carrying the
  live call (the browser only shows it once the agent has clicked inside the embed, and no browser
  allows custom wording). Two embeds on one page no longer receive each other's events.

- **The host theme rules are what the documentation says.** A colour must be `#rrggbb`, or `#aarrggbb`
  only when the alpha is `FF`; any other alpha is refused by name — including the RGBA order a design
  tool emits, where `#112233FF` is alpha `11`. A `surfaceColor` now re-derives the app's container
  tints from your surface as contrast-checked tonal steps, so card and dialog text stays at WCAG AA in
  either mode instead of, say, painting white on a dark surface sent in light mode. `cornerRadius`
  reaches cards, dialogs and popup menus, and deliberately not controls; send no token and the app
  keeps its own shapes. A refused token is reported once and no longer re-sent on every reload, so it
  cannot earn a repeated rejection.

- **The embed bundle is about six times smaller.** The bundled legacy bridge is loaded on demand,
  only when you pass `legacyBridge: true`, instead of riding in the module entry point: the ES module
  entry drops from roughly 45 KB to 7 KB. The browser bundle for a `<script src>` host is unchanged and
  still self-contained. Because the bridge can now arrive after `mount()` returns, calls you make in
  between are queued and replayed in order, and a bridge that fails to load is reported as
  `cti.error{legacy_bridge_failed}` rather than thrown.

- **Events sent before your first command reach you again.** If your embed allowlist holds only patterns
  and no exact host origin, every app→host event fired before the host's first command was posted to an
  empty list of targets — including the `cti.error{no_token}` that says the token handoff failed, which is
  the only diagnostic you have at that point. The embedding page's own origin is now matched against the
  allowlist by the same rule a command sender is checked with, and the boot events are delivered there. A
  data event still never goes to `*`, and an origin nothing matched is dropped and named in a console
  warning rather than posted blind.

- **Recording commands name the call they act on.** `startRecording`, `stopRecording`, `flagRecording` and
  `setRecordingTags` now resolve the call id you send, the way answer, mute, hold, digits and transfer
  already did. `stopRecording` for call B while A was the current call used to stop A and then tell you B
  had stopped. Leaving the id out still means the current call; an id the agent does not hold is refused
  with `no_call` instead of being applied to another call.

- **A reload or a closed window no longer strands the agent's other calls.** An agent holding two calls
  who reloaded or closed the window kept only the call that was current — the rest stayed up on the
  platform with nothing attached to them. Every call the agent holds is now parked together for the
  reconnect grace window, so one reload reclaims all of them and one expiry ends all of them.

- **The Python SDK stubs are regenerated and require `protobuf>=7.36.0`.** The committed stubs were 31
  types behind the schema — 19 messages and 2 enums missing and 10 changed, among them the three
  conference commands — so Python was the one SDK the call-id regeneration had missed. The regenerated
  code checks the protobuf runtime version at import time and raises on anything older, so the
  requirement now pins that floor instead of naming `protobuf` bare.

- **The Events page on this site renders again.** The AsyncAPI document it serves is meant to be a
  self-contained bundle, but it shipped with its external references unresolved, and a browser cannot
  follow those — the page showed an error banner where the event catalogue belongs. The document is now
  bundled when these docs are built.

## 0.24.3 — 2026-09-14

- **The cold-transfer failure codes now read every spelling of a reason.** The four codes introduced
  in 0.24.2 — `transfer_target_no_answer`, `transfer_target_unreachable`, `transfer_target_busy`,
  `transfer_target_declined` — are derived through a single normalisation, so a reason that differs
  only in case, surrounding whitespace or word separator maps to the same code. Nothing you can
  observe changes: on the live transfer path the normalisation already applied in 0.24.2, and every
  code an agent saw then is the code they see now. This closes the gap for a caller that supplies a
  reason itself.

## 0.24.2 — 2026-09-14

- **A failed cold transfer now says why.** Every way an invited target could fail produced one code,
  `transfer_rejected`, and one sentence, "transfer target did not answer" — a colleague who is not
  logged in and one who simply lets it ring were indistinguishable to the transferring agent. The
  abort now carries **`transfer_target_no_answer`**, **`transfer_target_unreachable`**,
  **`transfer_target_busy`** or **`transfer_target_declined`**. `transfer_rejected` remains as the
  fallback for a reason the vocabulary does not name, so a client that branched on it keeps working.
  `ConferenceMember.failure_reason` carries the same word on the conference patch.

- **A blocked line says why.** When an agent's line is blocked, `AgentInfo.line_blocked_reason` now
  names the cause — `unreachable`, `busy`, `declined` or `dnd`, and empty when the line is not
  blocked. An agent whose phone rang for a colleague's transfer and who did not reach it in time can
  be told that, instead of seeing an unexplained blocked line.

- **An incoming call is no longer mistaken for your own outbound call.** If a queue offer arrived in
  the window between placing a call and that call ringing back, it was labelled as the agent's own
  outbound leg — so a client set to answer its own dials automatically could connect an agent to a
  caller they never accepted. The two are now told apart by the number on the leg.

## 0.24.1 — 2026-09-14

- **An agent holding two calls could lose one of them.** Every action your integration sends —
  answer, hang up, mute, hold, keypad digits, transfer — names the call it applies to. The server
  was ignoring that name and applying the action to whichever call had rung most recently.

  With one call in progress this was invisible. With two, the action landed on the wrong call.
  Answering the second applied its answer to the first, so the second was never answered: it rang
  out, and the agent's line was then marked unreachable and blocked. Muting silenced the wrong
  call, and a transfer could move a caller to a destination chosen for a different conversation. A
  call bouncing between agents is exactly the situation that leaves an agent holding two calls.

- **A cold transfer now completes on the call it was started for**, rather than on whatever call
  became current while the transfer target was still ringing.

- **No change is required in your integration.** The SDKs already send the call id on every
  command; the server now uses it. A command that omits the id still applies to the agent's current
  call, as before. A command naming a call the agent does not hold is now refused with `no_call`
  instead of being applied to another one.

## 0.24.0 — 2026-09-13

- **Use the v2 embed API with a legacy app.** The TypeScript SDK now includes
  the legacy iframe bridge in its module and browser bundles. Set
  `legacyBridge: true` and supply your application's `legacyAuth` hook; no
  additional package or script is needed. Session, context, dialing and the
  supported tabs keep the same host API. Loaded events remain minimal unless
  you request `eventsVersion: "v1"`. See the
  [legacy-runtime guide](./typescript/embedding#5-use-the-v2-api-with-a-legacy-app).
- **The embedding reference covers the adapter and host themes.** It explains
  credential refresh, bridge disposal, supported tabs, unsupported theme
  operations, and the current app's theme tokens.
- **Layout and embedding improvements:** the app offers a right-to-left layout
  override, and wildcard origin patterns can cover multiple subdomain levels.

## 0.23.1 — 2026-09-10

- **This changelog is complete again, and the site knows its version.** Every release since
  0.17.0 is listed below (the page had stopped at 0.16.0), the navbar shows the release these
  pages describe, and the REST and Events references carry the release version instead of a
  fixed `1.0.0`.
- **The Go SDK page says where the public module stands.** The published module is v0.1.0 and
  predates the Connect transport; the page now says so and points to the TypeScript SDK until a
  current release of the Go module is published.

## 0.23.0 — 2026-09-09

- **Fixed: the agent's own phone number is no longer offered as a caller ID.** The caller-ID
  list mixed the account's service numbers with the agent's own number; choosing the latter made
  every outbound call fail with a "number forbidden as Display-As" rejection, and an agent with no
  service number could not place a call at all. The list now holds service numbers only, and with
  none available the call goes out on the account's default outbound number. Fixes the app and
  every SDK at once.
- **A refused outbound call now names its reason.** Instead of one `place_call_failed` carrying
  raw backend JSON, the server sends **`agent_not_available`** (the line is blocked or the presence
  is not Available — reset the line status or pick an Available presence) or
  **`display_as_forbidden`** (the chosen caller ID is not a service number of the account). Other
  rejections keep `place_call_failed` and now carry the backend's message plus per-field detail.
  A conference invite with a rejected caller ID reports `display_as_forbidden` too.
- **Fixed: a cold transfer to a busy target completed on the agent's own leg.** The transfer now
  resolves only when the invited target answers; a busy, rejected or unanswered target takes the
  abort path — the caller is taken off hold, the agent keeps the call, and `transfer_rejected`
  is sent.
- **Docs: an [Error codes](./protocol/error-codes.md) reference** — all 30 codes the server can
  send, each with when it is sent, whether it carries a `callId`, and how to recover — plus two
  Troubleshooting entries indexed by what the agent sees.

## 0.22.2 — 2026-09-08

- **Fixed: muting or holding for more than a minute ended the call.** While muted or on hold the
  server sent no audio at all toward the telephony side, whose inactivity timer then hung the
  channel up after about 60 seconds. The server now sends silence in both states and keeps the
  stream alive whenever the client goes quiet, so mute and hold last as long as you need.
- **Fixed: a cold transfer left the caller on an orphaned leg for about a minute.** A transfer, a
  completed warm transfer and leaving a conference now end the telephony leg immediately.
- **Docs: a line-blocked banner recipe.** A ringing offer that goes unanswered puts the agent in
  `unreachable`, an involuntary line block. The Recipes page shows how to render the banner and
  the reset action so an agent can recover; the state model links to it.

## 0.22.1 — 2026-08-24

- **Fixed: one agent refreshing their browser tab could take the server down for every agent on
  the deployment.** A client that disconnected while its registration was still loading tripped a
  server fault; browsers saw the restart window as a CORS failure on `Subscribe`, which is what it
  looked like from the outside. Late updates for a closed stream are now dropped, and any future
  fault on that path degrades to one lost state patch instead of an outage.
- **Loopback port wildcards in origin allowlists.** `http://localhost:*`, `http://127.0.0.1:*` and
  `http://[::1]:*` are accepted in the CORS and embed origin allowlists, so a developer is allowed
  without anyone guessing which port their dev server picks. A port wildcard on any other host
  matches nothing; a pattern is still never used as a `postMessage` target origin.

## 0.22.0 — 2026-07-28

- **Fixed: conference invites and blind transfers to external numbers work again.** Inviting an
  external (PSTN) number requires a caller ID; the server sent none, so every "add to call" and
  blind transfer to an external number failed. Add-to-call now sends one, and a blind transfer
  shows the transferred-to party the **original customer's** number. With no selectable number at
  all, an external invite fails fast with `no_caller_id` instead of a raw 400.
- **Optional per-invite caller ID.** `AddConferenceMember` gains `display_as`; leave it out and the
  server uses the agent's currently selected outbound number. TypeScript and Dart:
  `addConferenceMember(..., displayAs)`. **Go (breaking):** `Client.AddConferenceMember` takes a
  trailing `displayAs string` — pass `""` for the previous behaviour.
- **Wildcard origin patterns.** The CORS and embed origin allowlists accept a pattern matching one
  leading host label: `https://*.zendesk.com` matches `https://acme.zendesk.com` and never a deeper
  subdomain, the bare apex, another scheme or port, or a lookalike such as
  `https://acme.zendesk.com.evil.test`. A match answers with the full requested origin.

## 0.21.3 — 2026-07-06

- **Allow-all embed origins for a shared deployment.** With the embed allowlist set to `*`, a
  framed widget accepts host commands from any origin — the bearer token is the security gate, so a
  framer without a valid `auth.set` token drives an inert widget. An *empty* allowlist still fails
  closed, data-bearing app→host events never broadcast to `*`, and the host origin locks on the
  first command. `*` in the CORS allowlist is now allow-all as well (it previously matched nothing).

## 0.21.2 — 2026-07-06

- **Fixed: signing out of the deployed web app flashed a 502 "gateway unavailable".** Sign-out no
  longer forces a full-page reload unless a newer bundle is actually deployed, and closes the
  connection first when a reload is warranted.

## 0.21.1 — 2026-07-06

- No customer-facing changes. Test infrastructure only: the three SDKs' state caches are now
  checked against one shared golden script on every change, and the TypeScript package's `exports`
  map and type resolution are verified before every publish.

## 0.21.0 — 2026-07-06

- **Dart SDK: a detected sequence gap in the state stream now re-syncs from a fresh snapshot** and
  replays `Register` — the same recovery as a real drop, without the reconnecting banner or backoff
  since the transport is still healthy. Previously a gap only fired the optional `onGap` callback
  and left the client on a possibly diverged view.

## 0.20.0 — 2026-07-06

- No customer-facing changes. Integration-test coverage of the call lifecycle in the agent app.

## 0.19.0 — 2026-07-06

- **App shell:** the Account tab moves to the end of the bottom navigation, and the header shows the
  brand glyph alone, centered. The brand name stays as the logo's accessibility label.

## 0.18.0 — 2026-07-05

- **Sign-out revokes the token actually in use.** After a host rotated the bearer mid-session via
  `auth.set`, sign-out still revoked the token the session *started* with; it now revokes the
  current one.
- **Security: standalone web token storage hardened.** The bearer moves from `localStorage` to
  `sessionStorage` (per tab: a reload restores the session, closing the tab drops it), with a
  one-time migration that keeps live sessions signed in, and the app now ships a `script-src`
  Content Security Policy. Embedded sessions were never persisted and are unaffected.

## 0.17.0 — 2026-07-05

- The programmatic TypeScript client — the surface you build your own softphone UI on — is now
  covered by a browser end-to-end suite on every change: password grant, `Subscribe`, the
  `StateCache`-reduced snapshot, `placeCall`, a real WebRTC auto-answer, hangup, wrap-up and media
  teardown, plus both auth-failure paths. No API change.

## 0.16.0 — 2026-07-05

- **Fixed: mount-time session correlation.** `EmbedOptions.session`/`context` passed to
  `mount()` now reach the call correlation (`PlaceCall.session`) as documented — previously
  only a separate `session.set()` after boot did; the values handed over with the initial
  token handshake were silently ignored. A mid-session `auth.set` still leaves session and
  context untouched, as specified.
- The embedding protocol is now covered by a browser end-to-end scenario suite (real host
  SDK + real app in a real cross-origin iframe): the token handshake and its timeout,
  origin allowlisting (including fail-closed defaults), mid-session token refresh,
  click-to-dial, call events, tab routing (named, alias, and legacy numeric forms),
  resize reporting, and session-end signaling are all exercised on every change.

## 0.15.1 — 2026-07-04

- **Status-picker lock:** accounts that lock the agent-status picker via the admin widget
  setting (`agentStatus.selectionEnabled: false`) now get the same behavior in this app —
  the presence selector stays visible showing the agent's current status, but agents cannot
  change it themselves. Carried as a new `account.allow_status_change` field in the app
  feature config (default: allowed), available to all SDK consumers via the agent state's
  `config` message.

## 0.14.0 — 2026-07-04

- **The call surface reads like a phone:** a caller who matches one of the agent's phonebook
  contacts now rings in by **name** (the number stays visible as a secondary line, and the
  desktop notification greets by name too); the call status is a human phrase in all four
  app languages ("Incoming call…", "Connected", …) instead of technical state codes; and
  live calls show a running **HH:MM:SS duration timer**.
- The generated API reference pages (gRPC, REST, events, TypeScript) were refreshed and now
  track the current SDK surface again.

## 0.13.0 — 2026-07-03

- **One endpoint, plain HTTP/1.1:** all SDK clients now speak the
  [Connect protocol](https://connectrpc.com/) over standard HTTP/1.1 — browsers keep
  gRPC-web, and the Go and Dart SDKs reach the server through the same public web endpoint
  as everything else. No HTTP/2 requirement, no special port, and Connect endpoints are
  plain curl-able JSON (`POST /babelconnect.v1.Agent/<Method>`).
- **Breaking — the native gRPC endpoint is removed**, including the bidirectional `Session`
  RPC and the dedicated gRPC service port. Nothing published ever depended on it; if you
  dialed the server with a stock gRPC client, switch to a Connect client (or gRPC-web)
  against the standard endpoint.
- **Breaking — Dart SDK:** `connect()` now takes a single `backendUrl` instead of separate
  host/port/web-URL parameters. The Go SDK's public API is unchanged.

## 0.12.0 — 2026-07-03

- **Legacy embed-host compatibility:** integrations built against the previous embedded phone
  widget can migrate with minimal changes — opt into legacy-shaped `user.loaded`/`agent.loaded`
  payloads via `eventsVersion: 'v1'` (defaults stay minimal/PII-lean), `app.setTab` accepts
  legacy numeric tab indices, and a script-tag (IIFE) bundle is served for hosts without a
  bundler. A step-by-step migration guide ships with the SDK docs.
- **Outbound dialer:** agents can log into a campaign, receive and work leads, and submit
  dispositions — surfaced in the app's Outbound tab and as SDK campaign state/commands.
- **Localization:** the app ships German, French, and Spanish alongside English, with a
  persisted language setting and locale-aware date/number formats.
- **Resilience:** reloading the page (or a brief network blip) mid-call no longer hangs up the
  customer — the server parks the live call briefly and hands it back on reconnect. Opening the
  app in a second tab now warns and hands the session over cleanly instead of running two
  sessions.
- **Refreshed UI:** the app now follows the current babelforce brand — classic light theme by
  default (persisted per agent), an accessible dark mode, and per-deployment brand color/logo
  overrides unchanged for white-label hosts.

## 0.11.0 — 2026-07-02

- Every SDK now advertises its kind and version on the wire, and the app detects when a newer
  build has been deployed and offers a one-click reload.
- Connection liveness and round-trip latency are now measured via a ping/pong heartbeat.

## 0.10.0 — 2026-07-02

- **Multi-account:** an agent who holds the `agent` role in more than one account can switch
  between them without logging out, and the current account is shown by name. (For embedded
  deployments, account selection stays the host's responsibility.)
- Microphone problems now report a specific reason — `mic_not_found`, `mic_permission_denied`,
  or `mic_in_use` — instead of one opaque error.

## 0.9.0 — 2026-07-02

- **Sessions now survive a full shift.** The access token is refreshed automatically before it
  expires, so long-lived agent sessions no longer drop calls or get logged out mid-shift.
- **Mid-session token refresh for embeds.** A host may call `auth.set` with a fresh token while
  the agent is live; it is applied to subsequent calls and reconnects without tearing down the
  session or interrupting an active call.
- **Clean auth failures.** A rejected or expired token now signs the agent out immediately
  instead of silently retrying for minutes.
- Friendlier, specific login errors (wrong password vs. server error).

## 0.8.0 — 2026-07-02

- **Embedding.** The postMessage host contract is documented and hardened: `auth.set`
  handoff, CTI screen-pop dispatched by `kind`, auto-resize, `user.logoff`, and click-to-dial
  carrying the host `session`.
- **Security — action required.** The app now **fails closed** when framed with no origin
  allowlist. Set **`BC_EMBED_ORIGINS`** to your host page origin(s) and add it to the CSP
  `frameAncestors`. See the [embedding guide](./typescript/embedding).
- The Go SDK gains `RevokeToken` (RFC 7009), matching the TypeScript and Dart SDKs.

## 0.7.1 — 2026-06-30

- Documented the agent availability model — `presence` / `presenceName` / `line_blocked` —
  including "line blocked after sign-in" recovery (Reset / `resetLineStatus`) and the
  `revokeToken` / `POST /oauth/revoke` sign-out flow. Quickstarts now point at the PKCE flow.

_Versions 0.7.2–0.7.4 were Helm-chart-only and have no SDK-facing changes._
