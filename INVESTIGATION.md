# Private T3 port investigation, 26 December 2026

Deferred before implementation on upstream main `45e8064ac565a428a2c610973d5ccc9cc3ed8328`. [Issue 116](https://github.com/InsForge/instaADE/issues/116) reports the exposure. It had no replies or linked PRs. None of the nine open PRs addressed private T3 publication.

## What the provider guarantees

The [OpenAPI document](https://api.instabox.sh/v1/openapi.json) defines `PublishPortRequest` for `POST /v1/machines/{id}/ports`. Explicit private access is supported. Check the returned port, access and endpoint. Omitted access preserves current access and defaults to public for a new port outside a private sandbox. A 503 with `private_ports_unavailable` must stop private pairing.

All 25 local v0.1.* release tags send only the port number in [publish_port](https://github.com/InsForge/instaADE/blob/45e8064/src-tauri/src/api/mod.rs#L383-L386). Both [proxy](https://github.com/InsForge/instaADE/blob/45e8064/src-tauri/src/t3proxy/hub.rs#L624-L630) and [direct pairing](https://github.com/InsForge/instaADE/blob/45e8064/src-tauri/src/sandbox/connect.rs#L526) use that request. Under the current schema they preserve an existing private binding. After deletion the same request can create a public binding.

## What still needs confirmation

1. A private desktop lists the ports and sees no binding. Another desktop publishes the port publicly. The first desktop sends an explicit private publish. The [publish operation](https://instabox.sh/docs/api/ports.md) can update the public binding and close its connections before the caller sees HTTP 200. Refusing after the response is too late. No documented create-only precondition or conditional update was found. Ask how to reject an existing public binding atomically and leave migration to the owner.
2. The [port guide](https://instabox.sh/docs/ports.md) documents a cookie for HTTP and WebSockets or a bearer header. [T3 already uses Authorization](https://github.com/InsForge/instaADE/blob/45e8064/src-tauri/src/t3proxy/runtime.rs#L391-L400). Only creation or rotation returns the port token. Rotation disconnects existing clients. Confirm the supported renewal or second-desktop flow alongside T3 authentication before implementing reconnect. No scheduled token expiry is specified.

Evidence came from public documentation, release source and GitHub discussion. No sandbox was started. No app changes or runtime tests were made.
