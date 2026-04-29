# SL Package Registry

The official package index for the [SL programming language](https://github.com/robruon/sl).

## Using a package

```bash
sl install geometry        # install by name
sl install https://...     # install from URL
sl search math             # search available packages
sl list                    # show installed packages
sl uninstall geometry      # remove a package
```

## Available packages

| Package | Description | Author |
|---------|-------------|--------|
| *(none yet — be the first!)* | | |

## Submitting a package

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide.

The short version:
1. Build your bundle: `sl bundle mylib.sl`
2. Host the `.slb` file as a GitHub release asset
3. Open a pull request adding your entry to `packages.json`

## License

The registry index (`packages.json`) is released under
[CC0 1.0 Universal](LICENSE) — public domain, no restrictions.
Individual packages retain their own licenses.
