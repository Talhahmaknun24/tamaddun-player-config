# tamaddun-player-config

Public remote config for Tamaddun Player (ad system, feature
modes, VIP key hashes, notice, update). Written by the Tamaddun
Player Admin app; read by the Player without login.

- `config/player.json` — the live config.
- VIP keys are stored only as SHA-256 hashes, never in plain text.
- Never commit tokens or secrets here.
