# [Meshagent](https://www.meshagent.com)

### Meshagent Flutter

## Participant-token renewal

With the default room client, `RoomConnectionScope` calls `authorization` for each reconnect. Use a callback such as `() => api.connectRoom(projectId: projectId, roomName: roomName)` backed by current account credentials. `staticAuthorization` remains available but cannot renew an expired token. A custom `roomClientFactory` owns its renewal behavior. A changed project, room, or WebSocket URL requires a new room connection.

Expiration and not-before checks remain enforced with no implicit clock skew. Renewal requires current authority; exchanging a participant token preserves its expiry and revocation bindings. See [participant token lifetime documentation](../meshagent-docs/rest_api/participant_tokens.mdx).
