# Day Tunes icon

`icon.svg` is the source for the ribbon note (concept 11): a violet and peach ribbon
on a dark plum background. Keep its background full bleed; Day supplies platform masks
and margins. Its semantic layers supply adaptive Android icons, Apple layered icons,
and a solid silhouette for monochrome appearances.

After editing the master, run from the project root:

```sh
python3 scripts/build-branding.py
python3 scripts/build-branding.py --check
```

This generates all platform icons under the ignored `build/day/host/` directory and
updates the checked-in in-app resources:

- `resource/images/app_logo.png`: full-color logo for About and idle players.
- `resource/vectors/app_mark.svg`: tintable silhouette for small interface marks.

Use `res::images::app_logo` and `res::vectors::app_mark` in app code. Do not edit those
derived files separately. The website reads the same SVG master through daysite.
