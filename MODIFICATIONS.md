# Notice of Modifications

This repository (`MorizeroDev/JUCE`, branch `milodyx/v9.0.7`) is a modified
version of the [JUCE Framework](https://github.com/juce-framework/JUCE),
maintained by MorizeroDev.

- **Upstream base**: `juce-framework/JUCE` tag `9.0.7` (`ae9ad0d7bc5f7a96d11c69b23c1560132aadb99a`)
- **Modification dates**: `2026-09-11`, `2026-12-15`, `2027-01-02` (rebased onto JUCE `9.0.7` on `2026-12-26`; this notice added on `2026-12-28` and updated on `2027-01-02`)
- **Licensing**: All upstream copyright notices, source file headers, and
  `LICENSE.md` are retained unchanged. This modified work remains licensed
  under the upstream JUCE licensing terms (AGPLv3 and commercial JUCE licence;
  see `LICENSE.md`).

## Summary of Modifications (`milodyx/v9.0.7`)

All modifications are scoped to the `juce_audio_devices` module:

| Date | Commit | Summary | Modified Files |
| --- | --- | --- | --- |
| 2026-09-11 | `a2a3f58e` | Follow macOS system default output device changes | `modules/juce_audio_devices/native/juce_CoreAudio_mac.cpp` |
| 2026-12-15 | `c5d8eaab` | Forward `audioDeviceError` callbacks through `CallbackMaxSizeEnforcer` (with unit test) | `modules/juce_audio_devices/audio_io/juce_AudioDeviceManager.cpp` |
| 2026-12-15 | `b6da9a48` | Fall back Android Oboe streams from exclusive to shared mode | `modules/juce_audio_devices/native/juce_Oboe_android.cpp` |
| 2026-12-15 | `91e2e0cb` | Report Android Oboe stream lifecycle and terminal errors to callbacks | `modules/juce_audio_devices/native/juce_Oboe_android.cpp` |
| 2026-12-15 | `1180d94d` | Expose Android Oboe routed output device ID (`AudioIODevice::getRoutedOutputDeviceId()`) and route-change notifications | `modules/juce_audio_devices/audio_io/juce_AudioIODevice.h`, `modules/juce_audio_devices/audio_io/juce_AudioIODevice.cpp`, `modules/juce_audio_devices/native/juce_Oboe_android.cpp` |
| 2027-01-02 | `b42b98e1` | Backport upstream Oboe NDK 30 `AAudioLoader` compile fixes (`google/oboe@da2161e37c`) | `modules/juce_audio_devices/native/oboe/src/aaudio/AAudioLoader.h`, `modules/juce_audio_devices/native/oboe/src/aaudio/AAudioLoader.cpp` |
