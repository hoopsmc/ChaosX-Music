# Chaos Redux Music
Idle as of 2027-01-01. This HOI4 companion lets Chaos Redux players hear alternate tracks while preserving super event triggers.
README.md records the integration plan. Match local audio filenames to music/chaos_redux_music_overrides.asset and enable both mods in the launcher.
Test an event and the station list in game. The replacement should play once and internal helper IDs should stay hidden.
Reuse existing event song IDs. Avoid duplicate station entries and vanilla localisation keys. Replace the theme by filename.
Ship script, descriptor, localisation and artwork changes together. Never commit sound files or generated tooling. A clean checkout has no audio.
