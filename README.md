# Unraid templates

Community Applications templates for Unraid.

| App | Template | For | Source |
|-----|----------|-----|--------|
| Cens-Arr | [censarr.xml](censarr.xml) | An NVIDIA GPU (needs the Nvidia Driver plugin) | [geoguy89/censarr](https://github.com/geoguy89/censarr) |
| Cens-Arr-CPU | [censarr-cpu.xml](censarr-cpu.xml) | No NVIDIA GPU; a much smaller image | [geoguy89/censarr](https://github.com/geoguy89/censarr) |

Cens-arr adds a second audio track, "Censored - English", to shows and films
with the profanity muted, and a matching subtitle track with the swears
masked. The original tracks are untouched and stay the default.

Install one or the other. Settings and history live in the appdata folder, so
switching later is only a matter of changing the image tag
(`:latest` for NVIDIA, `:latest-cpu` for CPU) and, for NVIDIA, adding
`--runtime=nvidia` to Extra Parameters.

## Installing without Community Applications

```bash
# NVIDIA GPU
wget -O /boot/config/plugins/dockerMan/templates-user/my-censarr.xml \
  https://raw.githubusercontent.com/geoguy89/unraid-templates/main/censarr.xml
# or CPU only
wget -O /boot/config/plugins/dockerMan/templates-user/my-censarr-cpu.xml \
  https://raw.githubusercontent.com/geoguy89/unraid-templates/main/censarr-cpu.xml
```

Then Docker → Add Container → Template → censarr (or censarr-cpu).
