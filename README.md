# Asterisk hotline setup

## Running Asterisk

```
podman run -d \
    --name archfuckup-pbx \
    --network=host \
    -v ./config/extensions.conf:/etc/asterisk/extensions.conf \
    -v ./config/pjsip.conf:/etc/asterisk/pjsip.conf \
    -v ./config/rtp.conf:/etc/asterisk/rtp.conf \
    -v ./sounds:/var/lib/asterisk/sounds/custom \
    andrius/asterisk:23.4.1_alpine-3.24
```

## Connecting a sip client (baresip)

```
pacman -S baresip
```

Create the config file

~/.baresip/accounts
```
<sip:helpdesk@127.0.0.1>;auth_pass=changeme123
```

Make sure to change the `~/.baresip/config` from `alsa` to `pulse` to get audio working.

Then start `baresip` and dial:

```
/dial s@127.0.0.1
```

## Generating audio

For now using kokoro.

```
podman run -p 8880:8880 ghcr.io/remsky/kokoro-fastapi-cpu
```

The audio samples have to be converted with ffmpeg:
```
ffmpeg -i sample.wav -ar 8000 -ac 1 -sample_fmt s16 sample-converted.wav
```
