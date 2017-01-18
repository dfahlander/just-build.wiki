You configure your build tasks within package.json itself under "just-build" attribute.

```
{
    "just-build": {
        "default": [
            "<CLI command 1> [--watch [grep-text]]",
            "<CLI command 2>",
            ...
        ]
        "task-name-1": [
            "<CLI command 1> [--watch [grep-text]]",
            "<CLI command 2>",
            ...
        ],
        "task-name-2": [
            "<CLI command 1> [--watch [grep-text]]",
            "<CLI command 2>",
            ...
        ],
    }
}
```