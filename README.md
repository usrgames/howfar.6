# howfar

The releases of howfar, a hunt for hidden hulls by sound, for the terminal from [usr.games](https://usr.games). Its page is [usr.games/howfar](https://usr.games/howfar), where it also plays in the browser.

This repository holds what a player downloads, and none of the game's source.

## Install

With [tty1](https://usr.games/tty1), the usr.games launcher:

```
tty1 install howfar
```

Or by hand, from the [latest release](https://github.com/usrgames/howfar.6/releases/latest): take the archive for your system, `howfar_OS_ARCH.tar.gz` (`darwin` or `linux`, `arm64` or `amd64`, or `windows`, `amd64` only), with `manifest.json` and `manifest.json.sig`. Check them as [KEYS.md](https://github.com/usrgames/usr.games/blob/main/KEYS.md#check-a-release-by-hand) says, then unpack the archive and run `./howfar`.

It needs a terminal of 80 columns by 24 rows or more.

## How to play

The manual page holds the rules and the keys: `tty1 man howfar`. It comes in the archive too, as `howfar.6`.

## Report a fault

[Open an issue](https://github.com/usrgames/howfar.6/issues/new) here. Say what you did, what happened, which terminal you use, and what `howfar -version` prints.

## License

You may download howfar, install it and play it, free of charge; [LICENSE](LICENSE) is the whole of what it allows. [NOTICES](NOTICES) holds the licences of Go and of the modules the game is built from.
