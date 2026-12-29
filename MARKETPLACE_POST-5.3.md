![Fish Audio|500x500](upload://7EOmEEunwYn4wrSXPElj0qGQ8Sb.png)

**This is the beta for openHAB 5.3.** On openHAB 5.0 - 5.2 use the [stable version](https://community.openhab.org/t/170848) instead.

A text-to-speech service for openHAB that speaks with the voices of [fish.audio](https://fish.audio), your own cloned voice included. It falls back to Google Translate's voice when fish.audio does not answer, and rules can speak through any audio sink without waiting for the clip to finish.

openHAB 5.3 moved to Jetty 12 and moved the text-to-speech API to a new package, so 1.0.1 does not start there. This version is built for 5.3 and has the same features as 1.0.1.

> **Beta:** the code passes all its unit tests against openHAB 5.3.0, but it has not yet been confirmed on a running 5.3 system. Please tell me how it goes, here or [on GitHub](https://github.com/Prinsessen/openhab-fishaudio-tts/issues).

## What you need

- A fish.audio account with **prepaid API credit** (the API is paid, pay-as-you-go), an API key, and the `reference_id` of at least one voice
- An audio sink: the Sonos binding's players, `webaudio`, `enhancedjavasound`, ...

How to get the key and a voice, all settings and the cost are in the [README](https://github.com/Prinsessen/openhab-fishaudio-tts/blob/openhab-5.3/README.md).

## Quick start

1. Create `/etc/openhab/secrets/fish-audio.json`, readable by the openhab user (mode `640`):

```json
{"api_key": "...", "reference_id": "<voice model id>", "model": "s2.1-pro", "language": "en", "speed": 0.9}
```

2. Add two items:

```java
String FishAudio_Say       "Say [%s]"        <speaker> { autoupdate="false" }
String FishAudio_LastError "TTS error [%s]"  <error>
```

3. Speak from a rule (JS Scripting):

```javascript
items.getItem('FishAudio_Say').sendCommand(JSON.stringify({
  text: 'Good evening. The front door is open.',
  voice: 'fishaudio:hal9000',
  sink: 'sonos:One:kitchen',
  volume: 45
}));
```

A single `reference_id` always becomes the voice `fishaudio:hal9000`. For more voices with names of your own, see the README.

The settings are under Settings -> Voice -> fish.audio Text-to-Speech.

## Coming from 5.2

Remove the old version first; do not have both installed. The settings, the secrets file and the items stay as they are.

## Resources

* **Download JAR:** [org.openhab.voice.fishaudio-2.0.0-beta.1.jar](https://github.com/Prinsessen/openhab-fishaudio-tts/releases/download/v2.0.0-beta.1/org.openhab.voice.fishaudio-2.0.0-beta.1.jar)
* **Release notes:** [2.0.0-beta.1](https://github.com/Prinsessen/openhab-fishaudio-tts/releases/tag/v2.0.0-beta.1)
* **Source code:** [github.com/Prinsessen/openhab-fishaudio-tts](https://github.com/Prinsessen/openhab-fishaudio-tts/tree/openhab-5.3)
* **License:** EPL-2.0
