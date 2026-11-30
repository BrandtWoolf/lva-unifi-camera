# Changelog

## 0.2.0

Multi-camera support. A single-camera install keeps its options, device
identity, PulseAudio names and ports.

- Run up to four cameras from one app, each as its own Assist satellite with
  its own name and area. Extra cameras are entered in plain fields on the
  Configuration tab and use ports 6063, 6073 and 6083.
- Closest camera answers: when several cameras hear the wake word, the one
  that heard it best takes the request and the others stay quiet. A near-tie
  goes to the camera on which UniFi Protect is detecting a person.
- A conversation belongs to the camera that started it. Other cameras ignore
  the wake word while it is listening, thinking, speaking or in a follow-up.
- With several cameras, a command spoken straight after the wake word keeps
  its first word: the answering camera first sends the audio from the moment
  the wake word ended.
- With several cameras, an assistant stuck in "listening" with no progress is
  reset after 15 seconds.
- Fix cameras going silent a few minutes after the app starts. The speaker
  bridge held one talkback session open for as long as it ran; it now opens a
  session when a sound starts and closes it a few seconds after the last one.
- Fix announcements that arrive as two files (a chime, then the message)
  playing only the chime, in multi-camera installs. A failed media request is
  reported with its real error instead of "youtube-dl failed".
- Log every arbitration decision with its scores, every playback with its
  camera, level and the audio sent to UniFi Protect, and the talkback format
  each camera asks for.
- Keep RTSP URLs out of the log when a stream cannot be opened.
- Update Linux Voice Assistant to 1.1.18.
- Add an icon and a logo.

## 0.1.3

- Link to Home Assistant's local voice assistant setup guide and explain how to
  create an assistant and assign it to the camera satellite.
- Document how to finish configuring the ESPHome satellite when its initial
  setup dialog keeps spinning.

## 0.1.2

- Persist the ESPHome device MAC so Home Assistant reconnects after add-on
  restarts and updates.
- Document the UniFi Protect G4 Instant as the currently verified supported
  camera.

## 0.1.1

- Clarify that the status-light automation uses the camera status-light switch
  provided by the UniFi Protect integration.
- Credit OHF-Voice/linux-voice-assistant as the project's upstream foundation.

## 0.1.0

- Initial Home Assistant OS add-on.
- Run the RTSP microphone bridge, Linux Voice Assistant, and Protect talkback
  bridge in a single supervised container.
- Persist assistant configuration and downloaded data across updates.
