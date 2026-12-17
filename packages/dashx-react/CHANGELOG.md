# Changelog

All notable changes to `@dashx/react` are documented in this file. Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions follow [SemVer](https://semver.org/).

## Unreleased

## [0.9.0] - 2026-12-17

### Added

- **`useInApp` returns `unreadMessagesCountPrecision`.** The unread count now stops at 100 by default; `AT_LEAST` means more than `unreadMessagesCount` are unread, so with the default cap show "99+". `DashXProvider` takes `inAppUnreadCountMax` to change the cap (1 to 1000) or `null` to count exactly; it is read once, when the client is created. Needs `@dashx/browser` 0.18.0 and a DashX API whose in-app unread count takes `maxCount` and returns `precision`.

## [0.8.0] - 2026-12-16

### Added

- **`useInApp({ loadMessages })` watches the message list only when it is needed.** Defaults to `true`. With `false` (for example while a notification panel is closed) only the unread count is fetched; `messages` keeps its last value and reloads when the option turns `true` again.
- **`useInApp` returns `isLoadingMessages`**, true until the message list first loads, so an empty inbox can be told apart from one still loading.

### Changed

- **Requires `@dashx/browser` 0.17.0.** The range moves from `^0.16.0` to `^0.17.0`. In-app read events update the cached list and refetch only the unread count instead of every watched query, refetches after socket reopens are coalesced, and paging ignores pages that span a list reset or account change.

## [0.7.0] - 2026-12-05

### Changed

- **Requires `@dashx/browser` 0.16.0.** The range moves from `^0.15.2` to `^0.16.0`. The provider's `autocapture` prop passes its options straight to the client, so it now accepts `maskAllText` (no element text or aria-label on clicks, except elements marked `data-dx-capture-text`) and `maskAllElementAttributes` (no ids, classes, links, names or data attributes, with a structural selector). Click capture also sends no text or aria-label from a clickable that contains opted-out content, a field or an editable region, never records the label of a card, password or one-time-code field, and never throws into the page.

## [0.6.1] - 2026-11-24

### Changed

- **Requires `@dashx/browser` 0.15.2.** The range moves from `^0.15.0` to `^0.15.2`, which brings two fixes to the provider's socket: a refreshed identity token for the same user no longer reconnects it (0.15.0 reconnected in a loop for an app that refetches its token whenever the socket opens), and `isConnected` turns false when the socket is closed with `disconnectWebSocket()`.

## [0.6.0] - 2026-11-18

### Added

- **`identityTokenProvider` on `DashXProvider`.** It fetches an identity token from your backend, such as a member token that keeps a workspace member online. The client calls it before the socket connects, before each token expires and once after the server refuses one, and reconnects the socket each time. It is read through a ref, so an inline function does not recreate the client.

### Changed

- **The provider's socket is the client's own (`connectWebSocket`).** A new `identityToken` prop or a renewed token reconnects it inside `@dashx/browser`, and a replaced client now closes its socket instead of leaving it open. `wsManagerRef` follows the current manager. `initializeWebSocket()` after a terminal close (a refused token, say) starts the socket over, fetching a fresh token when there is a provider; while the socket is connected or retrying it still does nothing.
- **Requires `@dashx/browser` 0.15** (for `identityTokenProvider` and `connectWebSocket` options). The range moves from `^0.14.4` to `^0.15.0`.

## [0.5.2] - 2026-10-07

- **Click and form submit autocapture.** `<DashXProvider autocapture={{ clicks: true }}>` records clicks on links, buttons and other interactive elements, and form submits, as `$autocapture`. `autocapture` alone still captures only page views and page leaves.

### Changed

- **Requires `@dashx/browser` 0.14.1** (for `clicks`). The range moves from `^0.14.0` to `^0.14.1`.

## [0.5.1] - 2026-10-07

### Changed

- **Requires `@dashx/browser` 0.14.** The range moves from `^0.13.1` to `^0.14.0`, so an app on `@dashx/browser` 0.14 (for `loadInAppChatAgent`) and `DashXProvider` share one client instead of the provider building its own from an older copy. No API changes here.

## [0.5.0] - 2026-10-06

### Added

- **`DashXProvider` accepts `autocapture`.** `<DashXProvider autocapture ...>` (or `autocapture={{ pageleave: false }}`) turns on `@dashx/browser`'s page view / page leave capture for the provider's client. It is started and stopped in an effect, so StrictMode's double render does not leave a second set of listeners behind. Route changes are picked up from the History API, so no router integration is needed.

- **`DashXProvider` accepts the privacy options** `maskPersonalDataProperties`, `customPersonalDataProperties` and `beforeSend`, and passes them to the client. Changing either masking option recreates the client. `beforeSend` is read on every event, so an inline function or a changed array takes effect without recreating it.

  Requires `@dashx/browser` 0.13.1 or later (`startAutocapture` and the privacy options). 0.13.0 was published from a stale build without them.

- **README** documents `DashXProvider`, autocapture and the privacy props.

## [0.4.1] — 2026-08-05

### Changed

- **`useInAppChatNotifications`'s `onActivate` now receives the message that raised the notification.**

  ```diff
  - onActivate?: () => void
  + onActivate?: (message: InAppChatMessageData) => void
  ```

  Notifications are tagged per conversation, so a surface watching more than one thread could raise several at once — but the old zero-argument callback gave the handler no way to tell them apart, and it closed over whichever message arrived last. Clicking an older notification opened the wrong conversation.

  **Backward compatible.** A `() => void` handler is still assignable and still behaves as before; take the parameter only if you need to route by `message.conversationId`. `InAppChatMessageData` is imported from `@dashx/browser`, same as the existing `renderBody` option on this hook.

## [0.4.0] — 2026-07-29

### Changed

- **BREAKING — In-App Chat no longer creates conversations; the caller supplies one.** `useInAppChat` and both widgets participate in an EXISTING conversation:

  ```diff
  - useInAppChat({ identityId, idempotencyKey, initialMessage? })
  + useInAppChat({ identityId, conversationId })
  ```

  `idempotencyKey` and `initialMessage` are gone, along with the create-on-mount behaviour. `<InAppChat>` and `<InAppChatButton>` take a required `conversationId` prop in place of `idempotencyKey`/`initialMessage`.

  **Why.** Creating a chat is now server-only in DashX: identity-token callers are rejected outright, and the operation requires an `accountUid` naming the visitor — a claim no browser should be able to make. The conversation's `data`/`issueProperties` are metadata the agent console trusts, so they must be derived server-side. `@dashx/browser@0.10.0` therefore removes `startInAppChatConversation`, which is what this hook used.

  **Migration.** Create the conversation in your backend (for JVM services, `dashx-java` ≥ 1.5.0 exposes `DashX.startInAppChatConversation(input)`), return the id to your client, and pass it in:

  ```tsx
  const { conversationId } = useMyBackendChatSession(); // your endpoint
  <InAppChatButton identityId="<chat-identity-id>" conversationId={conversationId} />
  ```

  `conversationId` accepts `null` while you're still fetching it — the hook stays idle (no subscription, no history fetch) rather than guessing, so you can render the widget unconditionally.
- **`conversationId` is no longer returned from the hook.** The caller now owns it, so echoing it back was noise. Everything else in the response is unchanged: `messages`, `isLoading`, `isConnected`, `error`, `sendMessage`.
- `sendMessage(text)` returns `false` when there is no `conversationId` yet (or the hook is disabled) — same contract as before, so callers that keep the composer populated on `false` need no change.
- **`@dashx/browser` dependency raised to `^0.10.0`** (a regular `dependencies` entry, as before), which is the release that removes the creation method.

### Unchanged

- History fetch, realtime subscribe, optimistic send + reconciliation, reconnect refetch, and the notification hook all behave exactly as before. `<InAppChatButton>` still activates lazily on first open, so a launcher the visitor never opens does no chat work.

## [0.3.0] — 2026-06-18

### Added

- **In-App Chat hook + widgets.** A two-way in-app chat surface for visitors:
  - `useInAppChat({ identityId, idempotencyKey, initialMessage? })` — manages the conversation lifecycle (start → subscribe → fetch history), exposes `messages`, `sendMessage(text)`, and loading/error state, and reconciles optimistic sends against the realtime echoes (deduping by message id and external uid). Refetches history on reconnect so a reply that landed during an outage isn't missed.
  - `<InAppChat>` — the chat surface (header / message list / composer).
  - `<InAppChatButton>` — a floating launcher that opens `<InAppChat>` in a popover. Props: `identityId`, `idempotencyKey`, `position` (`'bottom-right'` | `'bottom-left'` | `'top-right'` | `'top-left'`, default `'bottom-right'`), and `theme` (accent color, mode, roundness, …). The chat mounts lazily on open, so no conversation is created until the visitor opens the launcher.

  In-App Chat requires a visitor identity token configured on `DashXProvider` (see below); render the chat only once that token is available.

  Example — `<InAppChatButton>` with a `theme` override (all `ThemeProps` fields are optional and otherwise inherit from a surrounding `<Theme>` / `DashXProvider`):

  ```tsx
  <InAppChatButton
    identityId="<dashx-chat-identity-id>"
    idempotencyKey="main"
    position="bottom-right"
    theme={{
      accentBaseColor: '#6d28d9',
      mode: 'dark',
      roundness: 'large',
    }}
  />
  ```
- **`DashXProvider` identity props.** New optional `identityUid?` and `identityToken?`. When set, the identity is applied on both transports — the Apollo `X-Identity-Token` header and the WebSocket handshake — which is the visitor auth In-App Chat needs. Pass `null` to clear on logout; omit (`undefined`) to leave unchanged. Pair `identityUid` with `identityToken` to address the same identity on both transports.

### Changed

- **Bumped `@dashx/browser` to `^0.8.0`** — for the In-App Chat client methods, the `subscribeToChannel` helper, and the `setIdentity` "undefined = leave unchanged" semantics this provider relies on.
- **Identity is now applied synchronously at client creation**, and the provider reconnects its own WebSocket when `identityToken` changes (so tracked chat channels re-subscribe under the new identity). Existing consumers that pass neither `identityUid` nor `identityToken` are unaffected — no extra `setIdentity` call, no reconnect, and the client is not recreated.
