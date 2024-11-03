Kodi uses 1080p as its maximum for artwork, which isn't suitable for 4K displays. Use the following instructions to adjust this to your needs:

1. Go to [AddonSettings](https://github.com/pannal/plex-for-kodi/wiki/Advanced-%E2%80%90-AddonSettings)
2. Adjust "Poster resolution scaling %" and "Background image resolution scaling %" (for NVIDIA SHIELD 2019 Pro 300% is a working value for `Poster resolution scaling %`)
3. Add the following to [`advancedsettings.xml`](https://github.com/pannal/plex-for-kodi/wiki/advancedsettings.xml) (for 4K):
```
  <fanartres>2160</fanartres>
  <imageres>2160</imageres>
```
4. Restart Kodi

### Attention: This will increase memory usage and might lead to crashes depending on your device.