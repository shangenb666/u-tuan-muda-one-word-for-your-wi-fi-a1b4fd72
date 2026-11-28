# One Word for Your Wi-Fi

[![make.fun · u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72](https://make.fun/badge/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72.svg)](https://make.fun/bounty/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72?utm_source=github&utm_medium=readme&utm_campaign=u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72)
[![rank](https://make.fun/badge/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/shangenb666/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/rank.svg)](https://make.fun/bounty/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72)
[![reward](https://make.fun/badge/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/shangenb666/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72/reward.svg)](https://make.fun/bounty/u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72?utm_source=github&utm_medium=readme&utm_campaign=u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72)

Entry for the make.fun bounty "One Word for Your Wi-Fi"
(`u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72`).

## The word

**Ghosting** — 8 characters.

Home Wi-Fi that vanishes in the middle of a video call without a
word, exactly like a bad date. Everyone has watched the bars
disappear at the worst possible moment; the word needs no
explanation, which is the whole point of a one-word entry.

## The gate

The entry must be exactly one word, 1 to 20 characters, UTF-8
plain text — "Ghosting" is 8 characters, one word, no spaces.

## How it works

`main.py` (Python 3, standard library only) writes the single word
to `entry.txt` in the output directory given by the
`MAKEFUN_OUTPUT_DIR` environment variable (default `/output`).
It validates the gate first — exactly one word, 1 to 20 characters —
and never touches the network.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/wifi-out python3 main.py
cat /tmp/wifi-out/entry.txt   # Ghosting
```

## License

MIT — see `LICENSE`.
