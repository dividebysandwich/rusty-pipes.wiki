## Check your current audio backend:

```pactl info```

## Update apt

```sudo apt update```

## Install PipeWire

```sudo apt install pipewire pipewire-pulse pipewire-audio-client-libraries```

## Disable PulseAudio

```systemctl --user mask pulseaudio.socket pulseaudio.service```

> [!NOTE]
> Run as your user, not with sudo!

## Enable PipeWire

```
systemctl --user enable pipewire pipewire-pulse
systemctl --user daemon-reload
```

## Verify new audio backend

```pactl info | grep Server```

 This should now mention "on PipeWire" somewhere.

## Install Jack (Optional)

```sudo apt install jackd2 qjackctl```

Then run ```qjackctl``` to configure

