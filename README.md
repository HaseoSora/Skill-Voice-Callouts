# Skill Voice Callouts

Optional lossless voice pack for the ChaosGate Skill Voice Callouts plugin.

The plugin adds English and Japanese skill and spell voice callouts, with selectable character voices, previews, independent volume controls, and optional other-player callouts.

## Plugin update — v1.0.3

The v1.0.3 source update is available in the ChaosGate fork:

- Added **No Voice** to all six character classes.
- Voice selections are saved per character, including characters of the same class.
- English and Japanese voice preferences are remembered separately; No Voice applies to both languages.
- Character preferences are restored when switching characters or restarting.
- Existing class defaults and global/other-player voice settings are preserved.

Automated tests passed, and in-game character switching and No Voice were confirmed by the author.

**[View v1.0.3 plugin source and documentation](https://github.com/HaseoSora/ChaosGate/tree/bdde565b57303754ac5b93377ba4a3a1a2b6c405/examples/SkillVoiceCallouts)**

[View the source update commit](https://github.com/HaseoSora/ChaosGate/commit/bdde565b57303754ac5b93377ba4a3a1a2b6c405)

The v1.0.3 update passed the official automated check and build and was [automatically merged](https://github.com/dotChaosGate/plugins/pull/11) into the ChaosGate plugin registry. It will be available through the plugin manager once the signed plugin release is published. See the [official plugin submission](https://github.com/dotChaosGate/plugins/blob/main/submissions/SkillVoiceCallouts/manifest.json).

## Voice pack download

The existing lossless voice pack is still compatible. No new audio archive is required for v1.0.3.

**[Download the lossless voice pack](https://github.com/HaseoSora/Skill-Voice-Callouts/releases/tag/voice-pack-v1)**

If the pack is missing, use **Download voice pack** in the plugin settings. For manual installation, keep the ZIP intact in `data/pluginConfigs/SkillVoiceCallouts/`.

This repository hosts the voice-pack release and update information; the plugin source is maintained in the linked ChaosGate fork.
