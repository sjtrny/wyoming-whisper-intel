# Wyoming Whisper Intel

Docker container for Wyoming and Whisper on Intel GPUs. It is built on the Intel/oneapi-basekit container.

Forked from https://github.com/sjtrny/wyoming-whisper-intel. The only difference is to add the 'initial prompt' which helps the model be more accurate.

## Instructions

Minimal docker compose config below

```
services:
  wyoming-whisper:
    image: ghcr.io/malrogers7/wyoming-whisper-intel:latest
    devices:
      - "/dev/dri/renderD129:/dev/dri/renderD129:rwm"
    ports:
      - "7891:7891"
    environment:
      ONEAPI_DEVICE_SELECTOR: "level_zero:gpu"
      ZE_ENABLE_PCI_ID_DEVICE_ORDER: "1"
      WHISPER_MODEL: "small"
      WHISPER_LANG: "en"
      WHISPER_BEAM_SIZE: "5"
      WHISPER_HTTP_HOST: "127.0.0.1"
      WHISPER_HTTP_PORT: "8910"
      WHISPER_INITIAL_PROMPT: "glossary"
      WYOMING_URI: "tcp://0.0.0.0:7891"
    restart: unless-stopped
```
