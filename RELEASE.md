# Release History

*****************

## Unreleased

### New Features

* [[OND235-255]](https://ondewo.atlassian.net/browse/OND235-255) The vendored `ondewo/s2t` carries
  `TranscribeRequestConfig.silero = 13` (ondewo-s2t-api e1b0b31), the Silero arm of the `voice_activity_detection`
  oneof, so a Listener or Caller can send per-request Silero VAD options in `s2t_transcribe_request_config`.

### Improvements

* Built against ondewo-vtsi-api `105fb25529167cffa056da8d9dd5779f1f91d06c` (branch
  `feature/OND236-120-barge-in-cancel`, 9.7.0 plus the silero options). The vendored `ondewo/s2t` stubs are
  byte-identical to ondewo-s2t-client-python `70829d25def0d0f05d33c27f6363ebc761d97160`; the vendored
  `ondewo/{nlu,t2s,sip,qa}` stubs and `ondewo/vtsi` (docstrings aside) are 9.7.0's.

*****************

## Release ONDEWO VTSI Python Client 9.7.0

### Improvements

* Tracking API Version [9.7.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.7.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 9.6.1

### Bug Fixes

* Vendored protos byte-identical to the released service clients again: the vendored `ondewo/{nlu,qa,s2t,t2s,sip}`
  modules are generated from the verbatim `ondewo-nlu-api` 7.6.0, `ondewo-s2t-api` 7.6.0, `ondewo-t2s-api` 6.7.0 and
  `ondewo-sip-api` 5.7.0 protos once more, so they are byte-identical to `ondewo-nlu-client` 7.6.1,
  `ondewo-s2t-client` 7.6.3, `ondewo-t2s-client` 6.7.2 and `ondewo-sip-client` 5.7.3. 9.6.0 shipped them with
  re-wrapped docstrings (code identical), which broke a byte-for-byte install alongside those clients.
* Tracking API Version [9.6.1](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.6.1)
  ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) ); `ondewo/vtsi` is unchanged from 9.6.0.

*****************

## Release ONDEWO VTSI Python Client 9.6.0

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Every speech-to-speech and SIP setting that changes
  how a call behaves is settable per call through `CommonServicesConfig`. Every new scalar is `optional`: left unset
  it keeps the deployment's setting, a set value wins over it. New fields: `InterruptionHandlingConfig` 10-15,
  `TurnDetectionConfig` 16-20, `ResponseTimingConfig` 6-9, `NluVtsiConfig` 11-13,
  `S2tVtsiConfig.failure_sip_trigger = 3`, `DtmfConfig` 5-6, the new `BotTransferConfig`
  (`VoiceInteractionConfig.bot_transfer_config = 7`) and the new `SipVtsiConfig`
  (`CommonServicesConfig.sip_vtsi_config = 6`).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `Call.dialed_number = 30` (output only): the inbound
  number a carrier-trunk caller dialled.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) The AI Teams push backlog
  `NluVtsiConfig.ai_teams_push_max_age_seconds = 14` (default 30 s) and `ai_teams_push_max_spoken = 15` (default 2),
  `0` switching each off; `T2sVtsiConfig.synthesize_timeout_seconds = 4` and `cache_retention = 5`;
  `ResponseTimingConfig.nlu_call_stream_turn_timeout_seconds = 10` and `nlu_call_stream_turn_quiet_seconds = 11`; and
  `CommonServicesConfig.max_call_duration_seconds = 7`.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Documented: the dictation hold of ondewo-csi is on by
  default only for a turn whose NLU answer asks for a value (`DictationConfig.hold_enabled` unset), and
  `expected_input_enabled` defaults to `true`.

### Improvements

* Tracking API Version [9.6.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.6.0)
  ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) ). Field names are the proto names; the accessors
  follow each language's naming.

*****************

## Release ONDEWO VTSI Python Client 9.5.3

### Bug Fixes

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `loguru` is a runtime dependency. 9.5.2's `utils/keycloak.py` logs through it, but it was declared only in the `dev` extra, so importing the client from a wheel installed on its own raised `ModuleNotFoundError: No module named 'loguru'`; every environment that also installed `dev` hid it.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `test_runtime_imports_are_declared.py` (shared verbatim by every python SDK) fails for any third-party module the package imports that is not a declared runtime dependency.

*****************

## Release ONDEWO VTSI Python Client 9.5.2

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Offline-token start-up, as ondewo-nlu-client has it: `ClientConfig.refresh_token` (appended as the last field) hands the client a Keycloak *offline* refresh token instead of a password, and the client then never sends a password grant. `KeycloakTokenProvider(refresh_token=...)` (appended as the last parameter) starts with a `grant_type=refresh_token` exchange and auto-refreshes exactly as on the password path. Keycloak's brute-force detection counts failed LOGINS, so N processes booting at once with one technical user are a burst the realm penalises, while N refresh grants of one offline token are not (measured: 3/10 password grants accepted at 0 ms spacing, 10/10 refresh grants).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) A Keycloak config needs `password` OR `refresh_token`; when both are set the token wins, and a refused token is never answered with a password login. The token is redacted from the config's repr like the password, takes part (hashed) in the shared-provider registry key, so two token-only configs of different tenants never share a provider, and the `token_expiration_in_s` window is armed on both paths.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Tests: `test_client_config_refresh_token.py` and the offline-token classes of `test_keycloak_refresh_resilience.py`, both shared verbatim by every python SDK.

*****************

## Release ONDEWO VTSI Python Client 9.5.1

### Bug Fixes

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Keycloak token refresh: a failed refresh no longer ends the background refresh thread. Any exception from the token endpoint (a 502 from a proxy, a DNS failure, a restarting Keycloak, a dead offline session) escaped the thread target and killed it, and nothing re-armed it, so the access token lapsed for the life of the process. The thread now survives every failure and retries with backoff.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Keycloak token refresh: the per-call (lazy) refresh in `KeycloakTokenProvider.authorization_metadata()` honours the same failure backoff as the background thread, so a Keycloak outage no longer turns every gRPC call into a token request sent while the provider lock is held.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) A token that is still valid keeps being served when its refresh fails inside the 30 s expiry leeway; only an EXPIRED token raises. It raises `KeycloakAuthenticationError` whatever failed underneath: network errors (`requests.ConnectionError`, `Timeout`, `OSError`), a non-2xx status, a body that is not JSON or not a JSON object, a missing `access_token` and a non-numeric `expires_in` are all mapped to it with the original exception chained. A malformed response no longer changes any provider state.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `KeycloakTokenProvider.stop()` (and so `__del__`) skips the thread join once the interpreter is finalizing, so process exit on CPython >= 3.13 no longer prints "Exception ignored while calling deallocator". A token response without an `access_token` is reported by its field names only, never its values (a token response is credential material).

### Improvements

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) One Keycloak refresh implementation, byte-identical across the ondewo python SDKs (nlu, csi, s2t, sip, survey, t2s, vtsi): failed refreshes back off with full jitter from 5 s doubling up to 300 s, the background thread and the per-call path share that backoff, and a success resets it. Each failure logs one WARNING with the attempt number, the retry delay and how long the current token stays valid; the first success afterwards logs one INFO. No credential appears in either line.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) The token-endpoint HTTP timeout is 10 s (was 30 s): a refresh runs under the provider lock that every call reads its bearer token through, so this bounds how long a hung Keycloak can stall the client. Quoted Keycloak error bodies are cut at 500 characters.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `KeycloakTokenProvider` accepts `random_fn` (the jitter source, appended as the last parameter); the backoff is measured from the moment a failure is recorded, so an attempt that hung for the whole timeout does not schedule a retry that is already due.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) New `test_keycloak_refresh_resilience.py`, shared verbatim by every python SDK: every failure kind, the backoff ladder and its bounds, the shared lazy and background backoff, the still-valid-token path, 16 threads during an outage (one token request), a real daemon thread recovering after three different failures, malformed responses, credential-free logs, `stop()` during interpreter finalization and the credential-keyed provider registry.

*****************

## Release ONDEWO VTSI Python Client 9.5.0

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) New `IvrMenus` service: wrappers
  `ondewo.vtsi.client.services.ivr_menus.IvrMenus` and its async twin, exposed as `client.services.ivr_menus` on
  both `Client` and `AsyncClient` (and on the shared channel). Twelve RPCs create, validate, publish, clone and
  delete IVR menus, list their revisions, read the rendered dialplan, and start (`test_ivr_menu`, returns at once
  with the test `RUNNING`) and poll (`get_ivr_menu_test`) a test call. `IVR_NODE_TYPE_GOTO_MENU` jumps into another
  menu; `CallTarget.ivr_menu_name` transfers a call into a published menu (BLIND only); `Call.ivr_menu_display_name`
  and `Call.ivr_path`; events `VTSI_EVENT_IVR_MENU_CREATED` (1001) to `VTSI_EVENT_IVR_MENU_TESTED` (1006).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `Call.ivr_menu_name` (output only): the resource
  name (`projects/<project_uuid>/ivr_menus/<ivr_menu_uuid>`) of the IVR menu `Call.ivr_menu_display_name` names, so
  the menu is found by id instead of by its label; empty when the call did not pass an IVR menu.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `ondewo.s2t.speech_to_text_pb2` regenerated from
  ondewo-vtsi-api `c16097f` (ondewo-s2t-api `9b1c059`): `TurnDetectionOptions` chooses its turn detector with
  `oneof oneof_turn_detector` (`turn_detection_chat_llm_options`, `turn_detection_end_of_utterance_llm_options`,
  `turn_detection_ondewo_de_options`, `turn_detection_ondewo_de_fusion_options`,
  `turn_detection_pipecat_smart_turn_options`, the ONDEWO German and pipecat Smart Turn options with their own
  `end_of_turn_probability_threshold`); fields 3 - 5 are deprecated but still honoured. Byte-identical to
  the module of ondewo-s2t-client at the same s2t-api commit.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Warm transfer with an intro to the target:
  `VoiceInteractionConfig.warm_transfer_config` and `TransferCallRequest.warm_transfer_config` (`WarmTransferConfig`,
  every scalar `optional`), the outcomes `TRANSFER_OUTCOME_DECLINED`, `_NO_DECISION`, `_TARGET_UNAVAILABLE` and
  `_INTRO_UNAVAILABLE`, `CallTransferRecord.warm_intro` (`WarmIntroRecord`), the events
  `VTSI_EVENT_CALL_WARM_INTRO_*` (124-128) and `VTSI_EVENT_CALL_WARM_TRANSFER_OUTCOME_NOTICE_UNDELIVERED` (129).
  `VtsiProject` gains `warm_transfer_defaults`, `feature_availability`, `ivr_menus_enabled` and
  `transfer_target_directory`; `SoftphoneAccount.description`.

### Improvements

* Tracking API Version 9.5.0 of [ondewo-vtsi-api](https://github.com/ondewo/ondewo-vtsi-api) (unreleased; built
  against commit `2c261e2a01d3e57ca93aefdd5b69a87125fb7943`).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) The vendored `ondewo/nlu` stubs track
  ondewo-nlu-api `09169d1b766c4d19c123b9c072e80ff693fec3d9` (new `ondewo/nlu/logs.proto`,
  `Sessions.PrepareWarmTransferIntro`, agent and operations changes) and `ondewo/sip` tracks ondewo-sip-api
  `b92a13f63696a0bc013dda19d72166f87346282e`.

### Breaking Changes

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Generated with ondewo-proto-compiler 5.17.0
  (grpcio-tools 1.85.1, mypy-protobuf 5.1.0): every `_pb2.py` carries `# Protobuf Python Version: 7.35.1` and every
  `_pb2_grpc.py` `GRPC_GENERATED_VERSION = '1.85.1'`, and both refuse an older runtime at import. New runtime floors:
  `requires-python >=3.10`, `protobuf>=7.35.1,<8`, `grpcio>=1.85.1`. `grpcio-tools`, `grpcio-reflection` and
  `mypy-protobuf` are no longer runtime dependencies (nothing in the package imports them; `ondewo-client-utils`
  4.1.1 still declares the first two).

*****************

## Release ONDEWO VTSI Python Client 9.4.0

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `Calls.send_call_dtmf` (sync and async) presses
  DTMF keys on a connected call (`SendCallDtmfRequest.digits`, 1 to 64 of `0-9 * # A-D`); event
  `VTSI_EVENT_CALL_DTMF_SENT`. `VoiceInteractionConfig.dtmf_config` (`DtmfConfig`: `enabled`, `barge_in`,
  `inter_digit_timeout_ms`, `undeclared_policy`, all `optional`) configures the caller's keys per call.

### Improvements

* Tracking API Version [9.4.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.4.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `InterruptionHandlingConfig.interruption_fade_out_ms`
  (`optional int32`, field 9): the per-call barge-in fade-out length in milliseconds (default 100, valid range
  0 - 500, `0` = stop at once). The vendored `ondewo/nlu`, `ondewo/qa` and `ondewo/t2s` files are unchanged since
  9.3.0; `ondewo/s2t` changed (next item) and `ondewo/sip` tracks ondewo-sip-api 5.6.0 (`SipSendDtmf`), so pin
  `ondewo-sip-client` 5.6.0 next to this client.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `TurnDetectionConfig` configures the turn
  detection decision, its context and dictation per call: `conversation_context_turns`, `semantic_model_name`,
  `end_of_turn_probability_threshold`, `hold_bands`, `uncertain_min_words`, `incomplete_max_silence_seconds`,
  `exact_probability`, `final_merge_window_seconds` and a `DictationConfig` sub-message (a per-call category map;
  `generic` is not a category and is refused). Every field is `optional`; ranges are documented in
  ondewo-vtsi-api 9.4.0.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) The vendored `ondewo/s2t` stubs track the
  unreleased ondewo-s2t-api 7.6.0, including `UtteranceDetectionOptions.min_audio_chunk_size`, the pipecat Smart
  Turn fields of `TurnDetectionOptions`, `UtteranceDetectionOptions.transcribe_not_final_period_seconds` (the
  per-request partial-transcription period), `StreamingSpeechRecognition.transcribe_not_final_period_seconds` and
  `StreamingSpeechRecognition.transcribe_not_final` as `optional bool` (wire-compatible; unset means the S2T server
  default, now `true`, an explicit `false` opts out); they are byte-identical to ondewo-s2t-client-python's.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Per-call preemptive generation settings, every
  scalar `optional`: `NluVtsiConfig.preemptive_generation_config` (`NluPreemptiveGenerationConfig`:
  `max_drafts_per_turn`, `min_stable_dwell_seconds`, `min_interval_seconds`),
  `T2sVtsiConfig.preemptive_synthesis_config` (`T2sPreemptiveSynthesisConfig`: `enabled`, `chunked`) and
  `CsiVtsiConfig.preemptive_generation_config` (`CsiPreemptiveGenerationConfig`: `enabled`,
  `commit_wait_timeout_seconds`). `ResponseTimingConfig.preemptive_generation_enabled` is deprecated in favour of
  `CsiPreemptiveGenerationConfig.enabled` (still honoured alone; a conflicting pair is refused with
  `INVALID_ARGUMENT`). Ranges and defaults are documented in ondewo-vtsi-api 9.4.0.

*****************

## Release ONDEWO VTSI Python Client 9.3.0

### Improvements

* Tracking API Version [9.3.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.3.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 9.2.0

### Breaking changes

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) The singular caller and listener wrappers of
  `Calls` now call the RPC their name says, in both the sync and the async client. `delete_caller`,
  `stop_caller`, `stop_listener` and `delete_listener` used to take the PLURAL request
  (`DeleteCallersRequest`, ...) and call the plural RPC (`DeleteCallers`, ...), so the singular RPCs
  `DeleteCaller`, `StopCaller`, `StopListener` and `DeleteListener` were unreachable. They now take
  `DeleteCallerRequest`, `StopCallerRequest`, `StopListenerRequest` and `DeleteListenerRequest` and return
  `DeleteCallerResponse`, `StopCallerResponse`, `StopListenerResponse` and `DeleteListenerResponse`. Code that
  passed a plural request to a singular wrapper must call the plural wrapper instead - `delete_callers`,
  `stop_callers`, `stop_listeners` and `delete_listeners`, unchanged - or build the singular request.

### New features

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Wrappers for the three `Calls` RPCs that had
  none, in both the sync and the async client: `get_scheduled_caller` (`GetScheduledCaller`),
  `list_scheduled_callers` (`ListScheduledCallers`) and `cancel_scheduled_caller` (`CancelScheduledCaller`).
  Every RPC of every `ondewo.vtsi` service now has a sync and an async wrapper.

*****************

## Release ONDEWO VTSI Python Client 9.1.0

### Breaking changes

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Regenerated against ondewo-vtsi-api 9.1.0, which **removes the message
  `CampaignDisplayName`**: `campaigns_pb2.CampaignDisplayName` no longer exists. A campaign display name is now a
  plain `string display_name` member of each campaign selector oneof, and the project it is resolved in is a
  separate top-level `string vtsi_project_name` (REQUIRED with `display_name`). This affects
  `GetCampaignRequest`, `DeleteCampaignRequest`, `GetCampaignStatisticsRequest`, `StartCampaignRequest`,
  `StopCampaignRequest`, `HardStopCampaignRequest`, `ResumeCampaignRequest`, `ListCampaignCallsRequest` and
  `CampaignAssignment` (whose project is the enclosing `AddCallersToCampaignRequest` /
  `AddScheduledCallersToCampaignRequest.vtsi_project_name`). Every old field number is `reserved`, so the change
  is wire-safe and source-breaking only: replace
  `display_name=CampaignDisplayName(vtsi_project_name=p, display_name=d)` with
  `display_name=d, vtsi_project_name=p`, and `CampaignAssignment.campaign_display_name` with
  `CampaignAssignment.display_name`.

### New features

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) `Campaign` gained `campaign_common_services_config` (18, `CommonServicesConfig`) and
  `campaign_sip_caller_config` (19, `SipCallerConfig`): defaults of every call of the campaign, settable on
  `CreateCampaign` and `CampaignAssignment.new_campaign` and updatable through `UpdateCampaign`'s `update_mask`.
  The server merges each call's own `StartCallerRequest` config over them when the call is dispatched.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) A `google.protobuf.FieldMask field_mask` (partial response) on `CreateCampaignRequest`,
  `GetCampaignRequest`, `UpdateCampaignRequest`, `DeleteCampaignRequest`, `ListCampaignsRequest`,
  `ListCampaignCallsRequest` and every other listing: `ListCallersRequest`, `ListListenersRequest`,
  `ListScheduledCallersRequest`, `ListCallsRequest`, `ListCallLogsRequest`, `ListCallLogStreamsRequest`,
  `ListVtsiEventSubscriptionsRequest`, `ListWebhooksRequest` and `ListVtsiProjectsRequest`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) A `field_mask` (partial response) on every CRUD
  request of callers, listeners and calls: `StartCallerRequest` (4), `StartCallersRequest` (5),
  `StartListenerRequest` (4), `StartListenersRequest` (4), `GetCallerRequest` (4), `GetListenerRequest` (4),
  `GetCallRequest` (4), `StopCallerRequest` (2), `StopCallersRequest` (2), `StopListenerRequest` (2),
  `StopListenersRequest` (2), `DeleteCallerRequest` (2), `DeleteCallersRequest` (2), `DeleteListenerRequest` (2),
  `DeleteListenersRequest` (2), `StopCallRequest` (3), `StopCallsRequest` (3) and `StopAllCallsRequest` (2). Where a
  response wraps the resource, the paths are relative to the wrapped resource (`call_name`, not
  `caller.call_name`). An entry of a batch request must leave its own `field_mask` unset.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) New RPCs `UpdateCaller`, `UpdateCallers`,
  `UpdateListener`, `UpdateListeners`, `UpdateCall` and `UpdateCalls`, wrapped as `Calls.update_caller`,
  `update_callers`, `update_listener`, `update_listeners`, `update_call` and `update_calls` in both the sync and the
  async client. Each single request carries the resource, a required `update_mask` and a `field_mask`; a batch
  takes repeated single requests plus `vtsi_project_name`, is not atomic and answers one `Update*Response` per entry
  in request order. A caller / listener update changes only its STORED configuration (`sip_caller_config` /
  `sip_base_config` and `common_services_config`): a running container and its calls are never changed, and the
  update takes effect only when the server recreates the resource from it. A call's only updatable path is the new
  `Call.labels` (26, `map<string, string>`), which changes the stored call record and never the live call. The
  server refuses `UpdateCall` for the waiting call of a persistent listener or pooled caller
  (`FAILED_PRECONDITION`, `reason=call-not-started`), answers `UpdateListener` with `NOT_FOUND` for a stopped
  listener, and refuses a caller / listener update that moves an upstream endpoint without restating that
  upstream's stored credentials (`INVALID_ARGUMENT` naming the paths to add).
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) The callers and calls of a campaign. `Campaign`
  gained the output-only `campaign_callers` (20, `repeated string`, the resource names of the callers that placed an
  attempt of one of the campaign's calls, oldest first attempt first, at most 1000) and
  `campaign_callers_truncated` (21, `bool`). `ListCampaigns` fills them only when its `field_mask` names them. The
  complete, paginated listing is the new `oneof campaign { campaign_name = 5; campaign_display_name = 6; }` of
  `ListCallersRequest` and `oneof campaign { campaign_name = 16; campaign_display_name = 17; }` of `CallFilter`
  (`ListCalls`); a display name is resolved within the request's `vtsi_project_name`.

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Eleven new RPCs, wrapped in both the sync and the
  async client: `Calls.update_scheduled_caller`, `cancel_scheduled_callers`, `retry_scheduled_caller` and
  `get_call_statistics`; `Campaigns.get_campaign_call`, `cancel_campaign_calls`, `retry_campaign_calls` and
  `clone_campaign`; `Events.redeliver_webhook_events`; `Logs.export_call_logs` (a server stream: the async wrapper
  returns the iterator and does not await it); and `Softphones.get_softphone_registration`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Dry runs (`validate_only`) on the caller and
  listener start and update requests, `CreateVtsiProject`, `UpdateVtsiProject` and `DeleteCallLogs`; an
  `idempotency_key` on the batch starts, the campaign enrollments, `CreateCampaign`, `CloneCampaign` and
  `CreateSoftphoneAccount`; and a `request_id` on `TransferCall` and `InviteToCall`. The full list of behaviour
  changes is in the [ondewo-vtsi-api 9.1.0 release notes](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.1.0).

### Compatibility

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) `CommonServicesConfig`, `SipCallerConfig` and the messages they are built from moved to the new
  module `ondewo/vtsi/call_configs_pb2.py`. The package stays `ondewo.vtsi`, so fully-qualified names and the
  wire are unchanged, and `calls.proto` re-exports them with `import public`: `calls_pb2.CommonServicesConfig`
  is the very same class as `call_configs_pb2.CommonServicesConfig`, so existing imports keep working.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) A 9.0.0 server answers the `Update*` RPCs with
  `UNIMPLEMENTED`, never returns `campaign_callers` or `Call.labels`, and IGNORES a campaign selector on
  `ListCallers` / `ListCalls`, i.e. lists every caller / call of the project. A client that must not act on that
  superset checks that the server is 9.1.0 or newer first.

*****************

## Release ONDEWO VTSI Python Client 9.0.0

### Breaking changes

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Regenerated against
  [ondewo-vtsi-api 9.0.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.0.0), which renames
  `AsteriskConfigsFiles.sip_conf_file_string` to `pjsip_conf_file_string`. The `chan_sip` channel driver the old
  name referred to was removed in Asterisk 21, and the configuration file an Asterisk 22 server reads is
  `pjsip.conf`, so the field carried a name that described a file no supported Asterisk parses. **Field number 1
  and type `string` do not change and no `json_name` override is added**, so the change is binary wire-compatible
  in both directions and source-breaking only. In this client the name moves in three places in
  `ondewo/vtsi/projects_pb2.pyi` -- the attribute, the `AsteriskConfigsFiles` constructor keyword and the
  `ClearField` literal -- and in the serialized descriptor in `ondewo/vtsi/projects_pb2.py`. Rename the attribute
  and the keyword argument; nothing about the encoded bytes moves. The three sibling fields keep their names:
  `extensions.conf`, `queues.conf` and `modules.conf` exist unchanged under `res_pjsip` and only their CONTENT
  changes. The field deliberately does NOT gain the `optional` keyword -- on the create path `""` and unset are
  the same instruction, so presence would add a third state no server reads.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **The JSON key moves with it.** With no
  `json_name` override, `protoc` derives the key from the field name, so `MessageToJson` and `ParseDict` go from
  `sipConfFileString` to `pjsipConfFileString`. Any hand-written JSON mapping must move in the same step.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Eleven singular scalars in
  `ondewo/vtsi/calls.proto` gained the `optional` keyword, so that "the caller said nothing" stops being
  indistinguishable from "the caller said the default":
  `InterruptionHandlingConfig.transcribe_on_disabled_interruptions`,
  `TurnDetectionConfig.turn_detection_system_prompt`, `TurnDetectionConfig.turn_detection_user_prompt`,
  `AudioObjectStorageConfig.activate_audio_object_storage`,
  `AudioObjectStorageServicesActivationConfig.activate_s2t` and `.activate_t2s`,
  `MessageBrokerConfig.activate_message_broker`, and `MessageBrokerServicesActivationConfig.activate_s2t`,
  `.activate_nlu`, `.activate_t2s` and `.activate_sip`. Each keeps its field number and wire type; `optional`
  only adds explicit presence, which compiles to a synthetic one-member oneof that exists in the descriptor and
  not on the wire.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) What that presence change means for Python
  callers, measured against the 8.7.0 stubs in this package. `HasField` on those eleven names currently RAISES
  (`ValueError: Field ondewo.vtsi.MessageBrokerConfig.activate_message_broker does not have presence.`) and
  `FieldDescriptor.has_presence` is `False` for all eleven; from 9.0.0 both answer normally. And an explicitly
  assigned default now reaches the wire: `MessageBrokerConfig(activate_message_broker=False)` serialises to
  `b''` on the 8.7.0 stubs and to `b'\x08\x00'` on the 9.0.0 ones. Regenerate before relying on an explicit
  `False` arriving as an explicit `False` -- an un-regenerated client sends nothing, and a 9.0.0 server cannot
  tell that apart from unset. When you need to detect the difference in code, read
  `FieldDescriptor.has_presence`; a `HasField` probe raises on exactly the messages it is meant to classify.

### New features

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) `AsteriskConfigsVariables` gained two fields on
  the next free numbers, 7 and 8, making the SIP trunk's transport a per-project choice instead of a property of
  the image:
  * `SipTrunkTransport sip_trunk_transport = 7` -- `SIP_TRUNK_TRANSPORT_UNSPECIFIED` (0),
    `SIP_TRUNK_TRANSPORT_TLS` (1), `SIP_TRUNK_TRANSPORT_UDP` (2), `SIP_TRUNK_TRANSPORT_TCP` (3). Unset ==
    `UNSPECIFIED` == `TLS`, so **the zero value is the encrypted one** and a caller that says nothing gets an
    encrypted trunk. It takes no `optional` keyword: an enum whose zero IS a documented `*_UNSPECIFIED` sentinel
    already carries the third state.
  * `optional string sip_trunk_source_cidr = 8` -- the source address or CIDR the carrier sends from, e.g.
    `203.0.113.7/32`. REQUIRED when the transport is `UDP` or `TCP`, where the trunk is matched by source address
    rather than authenticated by a certificate, and ignored otherwise. A hostname is refused with
    `INVALID_ARGUMENT`. This one DOES take `optional`, so an explicit empty CIDR stays distinguishable from
    nothing sent and an `update_mask` can CLEAR it rather than assign `""`.

  Both are additive: an 8.x peer decoding a 9.0.0 message skips them as unknown fields.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) The comment on `ScheduledCaller.call_name` lost
  the words "asterisk sip", matching its `Caller` and `Listener` siblings. Listed only because it is
  source-visible: it moves no descriptor byte.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) New `Softphones` service (unreleased, in
  development): the generated `ondewo/vtsi/softphones_pb2.py`, `.pyi` and `softphones_pb2_grpc.py`, plus the
  wrappers `ondewo.vtsi.client.services.softphones.Softphones` and its async twin, exposed as
  `client.services.softphones` on both `Client` and `AsyncClient`. Ten RPCs manage softphone accounts
  (create/get/update/delete/list with field masks, a structured filter, paging and sorting), rotate their
  credentials, list/get/revoke their client certificates and return Zoiper provisioning. The SIP password
  and the PKCS#12 bundle are returned ONLY by `create_softphone_account` and
  `rotate_softphone_credentials`; never log those responses. `SoftphoneAccount.enabled` carries explicit
  presence: ask `HasField("enabled")`, since an unset value means `true` on create. New example
  `examples/softphones/create_softphone_account.py`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Answering machine detection (AMD): regenerated
  against ondewo-vtsi-api `7a3011d`, which adds `VoiceInteractionConfig.answering_machine_detection_config = 4`
  (`AnsweringMachineDetectionConfig`, enums `AmdAction` and `AmdSensitivity`, fourteen `optional` fields and two
  phrase lists) and `Call.redial_recommended = 19` / `Call.redial_reason = 20`. The AMD fields have explicit
  presence: ask `HasField`, because an unset field means the CSI container default. The vendored `ondewo/sip`
  stubs move from sip-api 5.4.0 to sip-api `2fff350` (status 22 `OUTGOING_CALL_ANSWERING_MACHINE`,
  `AnsweringMachineDetectionResult`, `SipStatus.amd_result`, `SipEndCallRequest.end_reason` / `amd_result`) and are
  byte-identical to those of `ondewo-sip-client` 5.5.0 generated from the same commit; install the two together, or
  the last installed copy of `ondewo/sip` wins. Pinned by `tests/unit/vtsi/test_answering_machine_detection_config.py`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) AMD voice message: regenerated against
  ondewo-vtsi-api `82f84ad`. `AmdAction` gains `LEAVE_VOICE_MESSAGE = 3`; `AnsweringMachineDetectionConfig` gains
  `voice_message_intent = 17`, `voice_message_max_beep_wait_ms = 18`, `voice_message_timeout_ms = 19`,
  `keyword_detection_active = 20` and `cadence_detection_active = 21` (all `optional`); `Call` gains
  `answering_machine_detection_end_description = 21`. The vendored `ondewo/sip` stubs move to sip-api `33d0367`:
  status 22 is RENAMED `OUTGOING_CALL_ANSWERING_MACHINE_DETECTED` and is no longer terminal (an AMD-ended call ends
  as `OUTGOING_CALL_FINISHED` with an AMD description), `ActionTaken.LEFT_VOICE_MESSAGE = 4`,
  `EndCallReason.ANSWERING_MACHINE_VOICE_MESSAGE_LEFT = 2` and the RPC `SipReportAnsweringMachineDetected`. They are
  byte-identical to those of `ondewo-sip-client` `ba915e2`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Carrier TLS verification: regenerated against
  ondewo-vtsi-api `f6547bf`, which adds `AsteriskConfigsVariables.sip_trunk_ca_certificates_pem = 9` (the PEM
  bundle of the CA certificate(s) the carrier's TLS certificate chains to) and
  `AsteriskConfigsVariables.sip_trunk_verify_server = 10` (default false). The server verifies the carrier's
  certificate only when both are given. Both carry explicit presence: ask `HasField`. Pinned by
  `tests/unit/vtsi/test_sip_trunk_tls_verification.py`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Campaigns, status streams and VtsiEvents:
  regenerated against ondewo-vtsi-api `cac5f44`. New service `Campaigns` (`ondewo/vtsi/campaigns_pb2*`, exposed as
  `client.services.campaigns`): create, get, update, delete and list campaigns, their statistics and campaign
  calls (with SIP status, description and attempts), start, stop, hard stop and resume, and the server-stream
  `StreamCampaignStatus`. A campaign caps the calls running at once with `max_parallel_calls` and retries a failed
  call up to `max_attempts` times. New service `Events` (`ondewo/vtsi/events_pb2*`, exposed as
  `client.services.events`): the `VtsiEvent` enum, CRUD for event subscriptions and webhooks (custom header values
  are write-only and returned masked), `TestWebhook` and the server-stream `SubscribeVtsiEvents`. `Calls` gains
  the unary RPCs `AddCallersToCampaign` / `AddScheduledCallersToCampaign`
  (`client.services.calls.add_callers_to_campaign` / `add_scheduled_callers_to_campaign`), which add callers to a
  campaign instead of starting them, `ScheduledCaller.campaign_name`, and the server-streams
  `StreamCallerStatus`, `StreamListenerStatus` and `StreamScheduledCallerStatus` (`client.services.calls.stream_*`).
  The async wrappers of all three services are hand-written (`ondewo:hand-written-async-service`), because a
  server-streaming RPC returns an async iterator that must not be awaited; use `async for`. Pinned by
  `tests/unit/vtsi/test_campaigns_and_events.py`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Campaign enrollment is its own RPC so that a
  rolling update fails closed.** Development builds of 9.0.0 carried it as a `campaign_assignment` field on
  `StartCallersRequest` / `StartScheduledCallersRequest`; a VTSI replica older than 9.0.0 does not know that field,
  ignores it and starts every caller at once. A replica that predates `AddCallersToCampaign` answers
  `UNIMPLEMENTED` and starts nothing. Do not fall back to `StartCallers` on `UNIMPLEMENTED`; retry later. The old
  field numbers (request 3, responses 3-5 / 3-4) are `reserved`, and a server refuses a request that still carries
  one with `INVALID_ARGUMENT`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) `AsteriskConfigsVariables.softphone_permit_cidrs
  = 11`: the source allow-list of a project's softphone accounts on both TLS ports, as full CIDRs. Empty uses the
  server's `ONDEWO_VTSI_ASTERISK_SOFTPHONE_PERMIT_CIDRS` (by default the private networks), which is also a
  ceiling every entry must lie inside.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Documentation carried by the regenerated stubs:
  `UpdateWebhook` states that moving a webhook to another origin (scheme, host or port) while custom headers are
  stored requires re-sending `custom_headers` with their real values (or an empty map), and
  `BaseServiceConfig.grpc_cert` states that the S2T, NLU and T2S certificates of a call are required unless the
  server runs with `ONDEWO_VTSI_ALLOW_INSECURE_UPSTREAM=True`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Request idempotency keys: regenerated against
  ondewo-vtsi-api `8ae9487`. `StartCallersRequest` (field 4), `StartListenersRequest` (3),
  `StartScheduledCallersRequest` (4), `AddCallersToCampaignRequest` (4) and `AddScheduledCallersToCampaignRequest`
  (4) gain an optional `string idempotency_key`: at most 255 printable ASCII characters, no whitespace; empty means
  no deduplication. A retry with the same key returns the response of the first successful attempt, on whichever
  replica it reaches, instead of starting the calls again. The key is scoped to the VTSI project and the RPC and
  retained for 24 hours by default. The same key with a different request is refused with `INVALID_ARGUMENT`; a
  retry while the first attempt is still running is answered `ABORTED` (retry later); a failed first attempt
  stores nothing. A replayed response carries no `common_services_config`. The single-resource RPCs take no key:
  send a batch of one. Pinned by `tests/unit/vtsi/test_request_idempotency_key.py`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Call control: regenerated against the
  ondewo-vtsi-api 9.0.0 call-control surface and the vendored ondewo-sip-api 5.5.0 `ondewo/sip`. Five new
  wrappers on `client.services.calls`, sync and async: `invite_to_call`, `remove_call_participant`,
  `set_call_media_control`, `stream_call_audio` (bidirectional; takes a request iterator whose first request
  carries `config`) and `listen_call_audio` (server stream, the grpc-web safe listen-only path). On the async
  service the two streaming wrappers are plain methods returning the grpc.aio async iterator, never coroutines.
  `TransferCallRequest` gains the typed `target` (`CallTarget`), `mode` (`TransferMode`), `headers` and
  `ring_timeout_s`; `TransferCallResponse` gains `outcome` (`TransferOutcome`), `resolved_target`,
  `sip_response_code` and `error_reason`; `Call` gains `media_control`, `participants`, `last_transfer` and
  `sip_call_id`; `VtsiProject` gains `transfer_phone_number_allowlist`; `VtsiEvent` gains 112-121. The vendored
  `ondewo/sip` is byte-identical to ondewo-sip-client-python 5.5.0 generated from the same sip-api commit -- install
  both from that commit, or the last installed copy wins. Pinned by `tests/unit/vtsi/test_call_control.py`.

### Bug Fixes

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) `make mypy` and `make flake8` run the gates that
  exist. `make mypy` ran `mypy --config-file=mypy.ini .` against a `mypy.ini` this repository does not have, and
  `make flake8` called a `flake8` that is installed nowhere (ruff replaced it). `make mypy` now runs mypy with the
  pre-commit hook's configuration (`pyproject.toml`), and `make flake8` is an alias of the new `make ruff`
  (`ruff check` + `ruff format --check`).
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) The GitHub release body is no longer empty. The
  `Makefile` sliced `RELEASE.md` for a heading reading `Release ONDEWO VTSI Client Python <version>` while this
  file, `README.md` and the ondewo-vtsi-api release generator all write `Release ONDEWO VTSI Python Client
  <version>` -- the same three words the other way round -- so the slice matched nothing and
  `gh release create -n ""` published a release with no notes and no error. Every release from 6.9.0 to 8.7.0
  except 8.3.0 shipped with a body of length 0. `tests/unit/test_release_notes_slice.py` now re-derives the
  pattern from the `Makefile` and fails when the current version's slice is empty, unterminated or heading-only.

## Release ONDEWO VTSI Python Client 8.7.1

### Improvements

* `Client` and `AsyncClient` take an opt-in keyword `use_shared_channel=True`: all services then share ONE gRPC channel built with `ondewo-client-utils`' `build_shared_channel` (one connection and one TLS handshake instead of one per service; measured in the library, 16 services over TLS: 44 ms per-service vs 6.5 ms shared). The default is unchanged. The service interfaces accept the keyword-only `grpc_channel=`.
* Built with [ondewo-proto-compiler 5.15.3](https://github.com/ondewo/ondewo-proto-compiler/releases/tag/5.15.3)
  (was 5.14.0), still against [ondewo-vtsi-api 8.7.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/8.7.0);
  the VTSI service surface is unchanged.

### Bug Fixes

* `ClientConfig` no longer prints the mutual-TLS private key `grpc_client_key` (added by `ondewo-client-utils` 4.1.0). `BaseClientConfig` declares it `repr=False`, but this class overrides `__repr__` and ignored that flag, so `repr()` / `str()` rendered the PEM in clear text. It is now redacted as `***REDACTED***`, as is every other field declared `repr=False`. The `ondewo-client-utils` floor is raised to `>=4.1.1`.
* Dependency: `ondewo-client-utils>=4.1.1` on Python >=3.12 (4.1.1 requires 3.12); older interpreters keep
  `ondewo-client-utils>=3.2.0`, whose config has no client key to leak.
* `Client` / `AsyncClient` `_initialize_services` takes a `BaseClientConfig` and narrows it with an `isinstance`
  guard: a config that is not a vtsi `ClientConfig` now raises `ValueError` instead of failing later (same as
  ondewo-nlu-client).

*****************

## Release ONDEWO VTSI Python Client 8.7.0

### Improvements

* Built against [ondewo-vtsi-api 8.7.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/8.7.0),
  which re-vendors [ondewo-nlu-api 7.1.0](https://github.com/ondewo/ondewo-nlu-api/releases/tag/7.1.0)
  (was 7.0.0) and [ondewo-s2t-api 7.5.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/7.5.0)
  (was 7.4.0). `ondewo/vtsi/**` is unchanged in that API release, so the VTSI service surface is
  identical and this client stays wire-compatible with 8.6.0.
* **This release exists for the vendored surface, not for the VTSI one.** This package ships
  `ondewo/vtsi` *plus* vendored copies of `ondewo/nlu` and `ondewo/{s2t,t2s,sip,qa}`, and those land on
  the same module paths as `ondewo-nlu-client` and `ondewo-s2t-client` in one site-packages. Measured
  against the 8.6.0 wheel: its `ondewo/nlu` tree differed from `ondewo-nlu-client` 7.1.2 in exactly
  `rag_pb2.py` / `.pyi`, and its `ondewo/s2t` tree from `ondewo-s2t-client` 7.5.0 in exactly
  `speech_to_text_pb2.py` / `.pyi`. A consumer pinning 8.6.0 next to those clients therefore resolved
  the skew by install order rather than by an error, which is the failure mode this lockstep bump
  exists to prevent.
* What the vendored surface gains: `speech-to-text.proto` adds the `VadMethod` and `TsdMethod` enums
  and the `Silero` and `WespeakerTsd` messages; `rag.proto` adds `RagCrawlerIncrementalConfig`.
  `RagCrawlerFilters` re-declares four fields as `[deprecated = true]` -- every field number, name and
  type preserved, so nothing on the wire changes.

*****************

## Release ONDEWO VTSI Python Client 8.6.0

### Improvements

* Tracking API Version [8.6.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/8.6.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 8.5.0

### Improvements

* Tracking API Version [8.5.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/8.5.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 8.4.0

### Improvements

* Tracking API Version [8.4.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/8.4.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 8.3.0

### Bug Fixes

* [[OND221-2830]](https://ondewo.atlassian.net/browse/OND221-2830) Regenerated with [ondewo-proto-compiler 5.13.0](https://github.com/ondewo/ondewo-proto-compiler/releases/tag/5.13.0), tracking ondewo-vtsi-api 8.3.0 in line with the angular, js, nodejs and typescript clients of this release.
* [[OND221-2830]](https://ondewo.atlassian.net/browse/OND221-2830) Tooling: `conventional-pre-commit` now runs before `giticket` at the commit-msg stage - with giticket first, its `[OND221-2830] fix: ...` rewrite was no longer valid Conventional Commits and every commit on a ticket branch failed.

*****************

## Shipped in 8.3.0 to 8.7.0 (listed here as "Unreleased" until 8.7.1)

### Improvements

* Regenerated against [ondewo-vtsi-api](https://github.com/ondewo/ondewo-vtsi-api) with the new optional field
  `AsteriskConfigs.asterisk_version`, which carries the docker image tag of the ONDEWO Asterisk image a VTSI project
  should start (e.g. `alpine-3.18-18.20.2`). The Asterisk version is therefore a per-project setting rather than a
  server-wide one.
* The field has **explicit presence**: leave it unset and the server keeps its configured default
  (`ONDEWO_VTSI_ASTERISK_IMAGE_TAG`); send an empty string and the server rejects the request. Ask
  `asterisk_configs.HasField("asterisk_version")` — reading the attribute returns `''` in both cases and cannot tell
  them apart.

### Bug Fixes

* `ClientConfig` no longer prints its credentials. `@dataclass` generates a `__repr__` that renders every field, so `log.debug(f"...{config}")` — or any traceback carrying locals — wrote the Keycloak password and the gRPC certificate to the logs in clear text. `repr()` and `str()` now render `password` and `grpc_cert` as `***REDACTED***`. An unset or empty value still renders as `None` / `''`: the marker reads as "set and sensitive", which misleads when the real fault is that nobody set it.
* **Behaviour change** for anyone who parsed the repr: read the attribute (`config.password`, `config.grpc_cert`) instead. Only the rendered text changed — the fields themselves, equality and `dataclasses.asdict()` are untouched.

*****************

## Release ONDEWO VTSI Python Client 8.2.0

### Improvements

* Tracking API Version [8.2.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/8.2.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 8.1.0

### Improvements

* Tracking API Version [8.1.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/8.1.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 8.0.0

### Improvements

* Tracking API Version [8.0.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/8.0.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 7.0.1

### Improvements

* Added functionality to pass grpc options to grpc clients based on [ONDEWO CLIENT UTILS PYTHON 2.0.0](https://github.com/ondewo/ondewo-client-utils-python/releases/tag/2.0.0)

*****************

## Release ONDEWO VTSI Python Client 7.0.0

### Improvements

* Tracking API Version [7.0.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/7.0.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 6.9.0

### Improvements

* Tracking API Version [6.9.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/6.9.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 6.8.0

### Improvements

* Tracking API Version [6.8.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/6.8.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 6.7.0

### Improvements

* Tracking API Version [6.7.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/6.7.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 6.6.0

### Improvements

* Tracking API Version [6.6.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/6.6.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 6.5.0

### Improvements

* Tracking API Version [6.5.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/6.5.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 6.4.0

### Improvements

* Tracking API Version [6.4.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/6.4.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 6.3.1

### Improvements

* `Projects` service: added `list_vtsi_projects` (the `ListVtsiProjects` RPC) to the client

*****************

## Release ONDEWO VTSI Python Client 6.3.0

### Improvements

* Tracking API Version [6.3.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/6.3.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 6.2.0

### Improvements

* Tracking API Version [6.2.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/6.2.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 6.1.0

### Improvements

* Tracking API Version [6.1.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/6.1.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 6.0.0

### Improvements

* Tracking API Version [6.0.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/6.0.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 5.0.0

### Improvements

* Tracking API Version [5.0.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/5.0.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Python Client 4.0.0

### Improvements

* Version alignment release: same code as 3.5.0, still tracking API Version [3.0.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/3.0.0)

*****************

## Release ONDEWO VTSI Python Client 3.5.0

### Improvements

* New client for VTSI API 3.0.0

*****************

## Release ONDEWO VTSI Python Client 3.4.0

### Improvements

* New client updates for retrieving minio data

*****************

## Release ONDEWO VTSI Python Client 3.3.0

### Improvements

* New client updates for s2t t2s nlu and sip

*****************

## Release ONDEWO VTSI Python Client 3.2.0

### Improvements

* New API changes
* CSI configs added so you can configure services like Rabbitmq

*****************

## Release ONDEWO VTSI Python Client 3.1.0

### Improvements

* New API changes
* CSI configs added so you can configure services like MINIO

*****************

## Release ONDEWO VTSI Python Client 3.0.0

### Improvements

* New API changes
* Adaptation to new changes of s2t and t2s
* client adaptation to changes

*****************

## Release ONDEWO VTSI Python Client 2.3.0

### Improvements

* different contexts can be used for each call in make multiple calls endpoint
* grpc_cert fields added to stt, tts and nlu configs

### Bug Fixes

* added nlu-client and sip-client as dependencies

*****************

## Release ONDEWO VTSI Python Client 2.2.0

### Improvements

* endpoint added to make multiple calls
* new multiple calls example added
* deleted manifest related code

*****************

## Release ONDEWO VTSI Python Client 2.1.1

### Improvements

* pushed to pypi

*****************

## Release ONDEWO VTSI Python Client 2.1.0

### Improvements

* changed voip to vtsi in some variable names
* lots of example scripts
* get_minimal_client has more and better defaults
* added 'initial_intent' config var
* removed many defunct proto endpoints

*****************

## Release ONDEWO VTSI Python Client 2.0.1

### Improvements

* made py2 importable

### Bug Fixes

* fixed grpc cert import bug

*****************

## Release ONDEWO VTSI Python Client 2.0.0

### Improvements

* added secure grpc authentication
* added an example listener deployment
* simplified call initiation (no difference between listners and callers)

### Bug Fixes

* fixed pip install namespace bug

*****************

## Release ONDEWO VTSI Python Client 1.2.1

### Improvements

* Added logo

*****************

## Release ONDEWO VTSI Python Client 1.2.0

### Improvements

* Cleaned the code
* Refactored the layout to be more in line with other clients
* Added LICESES etc for github
* Moved to Github

### Known issues not covered in this release

* CI/CD Integration is missing
* Code Quality checks
* Extend the README.md with an examples usage

*****************

## Release ONDEWO RELEASE Template

### New Features

### Improvements

### Bug fixes

### Breaking Changes

### Known issues not covered in this release

### Migration Guide

*****************
