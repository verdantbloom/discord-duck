# Discord Duck

Turns Spotify down while someone talks in Discord voice, then fades it back up.
Linux, PipeWire or PulseAudio (`pactl` / `parec`). No Discord token or bot needed:
it listens to the level of Discord's own playback stream.

## Install

    cp discord-duck discord-duck-panel ~/.local/bin/
    cp discord-duck.env.example ~/.config/discord-duck.env
    cp systemd/discord-duck.service ~/.config/systemd/user/
    systemctl --user daemon-reload
    systemctl --user enable --now discord-duck

`discord-duck-panel` is a small Tk window with sliders and an on/off switch (needs python3-tk).

## Settings (`~/.config/discord-duck.env`)

| Var | Default | Meaning |
|---|---|---|
| DUCK_PCT | 25 | Spotify volume while ducked, % of normal |
| DUCK_THRESH_DB | -45 | Discord level (dBFS) that counts as talking |
| DUCK_HOLD | 1.2 | Seconds of quiet before restoring |
| DUCK_SRC | WEBRTC VoiceEngine | Source app name |
| DUCK_DST | Spotify | App to duck |

License: 0BSD.
