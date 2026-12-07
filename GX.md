# The `gx` branch

sokol as the GX language bundles it (`modules/sokol/c` in the GX repo): upstream
[floooh/sokol](https://github.com/floooh/sokol) at a fixed revision, and GX's
changes on top, one commit each, every changed line marked `// GX:`.

- Upstream: `09558a10085705e664eed01bdaf0a6cdadd960dd` (2026-11-21)
- Shader compiler to match: [devdad/sokol-tools](https://github.com/devdad/sokol-tools), branch `gx`
- Tags: `gx-<upstream short sha>-<n>`, the one GX bundles is named in its `modules/sokol/UPSTREAM.md`

Moving to a newer upstream:

```
git fetch upstream
git rebase --onto <new upstream sha> <old upstream sha> gx
git push --force-with-lease origin gx
git tag gx-<new short sha>-1 && git push origin --tags
```

Only GX's own commits can conflict. Drop one when upstream has the same fix.
Update this file's upstream line in the same rebase.
