# Troubleshooting

### Issues displaying files

The most common cause for seeing a broken thumbnail or files returning errors on preview is that the cache has become corrupt. To fix this issue simple remove everything from the cache folder. This command can even be run while Efetch is still running. Remember to change [PathToEfetch] to the actual path.

```bash
rm -rf **[PathToEfetch]**/cache/*
```

This issue could be caused by a thread in Efetch crashing while trying to cache a file or by running Efetch as a different user.