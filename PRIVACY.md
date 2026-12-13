# ReRouter Privacy Policy

Updated December 13, 2026. ReRouter is developed by Jase Kindred.
Contact: jasekindred@gmail.com

This policy describes how the ReRouter app handles data. ReRouter does not require a ReRouter account. Chat history is stored on your device. On-device model inference does not send your conversation to an AI provider. Optional features such as web search, cloud models, and model downloads make network requests as described below.

## Inference and network requests

Selected on-device models run inference on the device after download. Downloads contact Hugging
Face, GitHub, delivery infrastructure or runtime publishers, which receive network metadata. Selecting a
local model does not disable search, page retrieval or model downloads.

OpenRouter receives the conversation context and supported attachments sent to its selected model
provider. Configured Mac servers receive the context sent to them, including enabled memory or
attachment text incorporated into prompts. Interactive-answer assessment can make an additional
request to the selected provider.

### Optional web search and page reading

When ReRouter uses built-in hosted search, the app sends a generated search query or a page URL to a ReRouter service hosted on Cloudflare. The service forwards the information needed to fulfill the request to a configured search or extraction provider, such as Parallel, Tavily, or Brave. A generated query can contain details from what you ask. The hosted search service is not a place where your ReRouter chat history is stored or synced by the app.

The production search service has request logging and tracing disabled, and its daily quota counter is currently off. This does not control what search providers retain or how they use requests. If one provider does not return a usable result, the service may send the same query or URL to another configured provider. Hosted search does not attach your local ReRouter device ID to provider requests, but the query or URL itself may contain identifying details. [Parallel’s published policy](https://trust.parallel.ai/faq) says it can retain customer data for support and debugging without a fixed deletion date unless a separate retention policy applies. [Parallel’s standard customer terms](https://parallel.ai/customer-terms) also permit it to use customer input and output to improve its models under those terms. See the [Tavily privacy policy](https://www.tavily.com/privacy) and the [Brave Search API privacy notice](https://api-dashboard.search.brave.com/documentation/resources/privacy-notice) for their practices. ReRouter does not promise that providers delete requests after answering. To ask about a specific request or request deletion where applicable, contact jasekindred@gmail.com. Avoid including sensitive details in a search query or page URL unless you want them sent to the provider.

Other search configurations may send queries to services such as SearXNG, Brave, Tavily, Exa, or DuckDuckGo. SearXNG can forward queries to upstream search engines. Page reading may contact the publisher directly or use an extraction provider. Services and websites may receive request information and network metadata, and may log or retain information under their own policies and service settings. If a daily hosted-search limit is enabled, the service stores a short-lived request count keyed by an app-supplied device identifier or, if unavailable, by IP address. This counter is separate from query content. ReRouter does not promise zero retention for hosted search.

Keep Web Search set to Off if you do not want automatic web lookups. Selecting an on-device model alone does not disable network features. HTTP local-server and SearXNG connections do not encrypt content or bearer credentials.

For visually useful answers, ReRouter may send a subject-focused photo query to the configured
web-search backend, with one alternate query when no usable image is found. It may fetch up to
six pages for each lookup and up to six existing answer-source pages as fallback, then validate
up to twelve distinct image candidates using the same public-destination and redirect checks.
Photos are fetched from their publishers/CDNs, without cookies. Image decoding and text-card
recognition run locally; no image-analysis model service receives the images. Up to 12 MB of
validated image bytes are retained in a bounded, memory-only cache to avoid fetching them again
when they display. Photo references and attribution are saved with the conversation; images are
not sent back as model input. Disabling automatic web search, requesting no web/photos, or using
an attachment-based task prevents this automatic discovery.

## Local storage

`ConversationStore` saves conversations, projects and settings as JSON in Application Support's
`RouterGlass` directory. `MemoryStore` saves memory JSON. `AttachmentStore` saves attachment bytes
separately. Unreadable-file recovery retains some older JSON copies.

Conversations, projects, attachment bytes and those recovery copies are written with the iOS Data
Protection class "complete unless open" (`ConversationFileProtection`): once the device locks, a
file that is not already open cannot be read until it is unlocked. Files left by earlier builds
are raised to that class at launch without rewriting their contents. The stricter "complete"
class is not used because Voice Mode saves turns while the device is locked. Settings and memory
JSON keep the platform default (protected until the first unlock after a restart); memories are
read during turns that can run while the device is locked. There is no additional application
encryption layer and no app-held key, so the files are ordinary JSON to the unlocked device and
are included in device backups as the backup's own protection allows. The class was checked by
reading it back on macOS; it has not been read back on an iPhone.

Provider API keys and local-server bearer tokens use Keychain generic-password items with
`AfterFirstUnlockThisDeviceOnly` accessibility. This permits access after first unlock and limits
migration; it does not limit access to times when the screen is unlocked.

Weights and derived caches are local. The document embedding cache explicitly excludes itself from
backup; that does not establish the same behavior for other data.

## Voice, camera, location and sharing

Voice Mode's coordinator requires on-device Apple speech recognition and device support. Recognized
text becomes model input; cloud-backed responses still send prompt context off the device.
Voice Mode speaks with the Gradium Phonon text-to-speech model, which runs on your device after a one-time download from GitHub. Apple's built-in speech synthesizer is a fallback. Spoken conversations use a dedicated on-device model (Qwen 3.8 2B by Empero AI, downloaded from Hugging Face), your selected model, Apple Intelligence, your Mac server, or a cloud model if you chose one. Dictation uses Whisper tiny, downloaded from Hugging Face on first use and run on your device.
Photos, camera frames and documents can contribute content to the selected model or research
pipeline. The share extension uses an app-group container. Background audio, Live Activities and
locked-device behavior require distribution testing.

When you ask about places near you, ReRouter uses your location to find them on Apple Maps and
show them on a map. Your location is not saved, and your exact position is never given to chat
models or web search.

## Optional coffee tips

Settings includes an optional one-time tip processed by Apple StoreKit. StoreKit requests product
availability/pricing and handles the payment confirmation with Apple. ReRouter verifies and finishes
the tip transaction on the device; it does not receive card details or send tip transactions to a
ReRouter server. Tips unlock no features. Apple's handling of account/payment information is subject
to Apple's terms and privacy practices. TestFlight purchases use Apple's test environment.

## Diagnostics and limitations

`AppLog` uses OSLog with string redaction by default. Opt-in DEBUG voice diagnostics
(`-RecordVoiceDiagnostics`) can record transcripts in a device log. Do not attach raw diagnostic
logs or archives to public issues. Release excludes that DEBUG implementation; third-party and
runtime logging still require verification.

No MCP client implementation was found in app source. No independent packet capture, provider
retention audit or complete SDK telemetry audit has been performed. This policy does not claim
entirely offline operation, no data collection or end-to-end encryption, because cloud models,
search backends and model downloads do receive what you send them.
