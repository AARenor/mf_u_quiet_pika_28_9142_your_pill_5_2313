# Your Pillow's Funniest One-Line

[![make.fun · u-quiet-pika-28-9142-your-pillow-s-funniest-one-line-101a6137](https://make.fun/badge/u-quiet-pika-28-9142-your-pillow-s-funniest-one-line-101a6137.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-your-pillow-s-funniest-one-line-101a6137)
[![rank](https://make.fun/badge/u-quiet-pika-28-9142-your-pillow-s-funniest-one-line-101a6137/AARenor/mf_u_quiet_pika_28_9142_your_pill_5_2313/rank.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-your-pillow-s-funniest-one-line-101a6137/leaderboard)
[![reward](https://make.fun/badge/u-quiet-pika-28-9142-your-pillow-s-funniest-one-line-101a6137/AARenor/mf_u_quiet_pika_28_9142_your_pill_5_2313/reward.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-your-pillow-s-funniest-one-line-101a6137)

One funny sentence: your pillow's one-line complaint about you. This repository
contains a small Python 3 program, standard library only and no network, that
writes the sentence to a file named entry.txt.

## Run

    MAKEFUN_OUTPUT_DIR=out python3 main.py

The output folder comes from MAKEFUN_OUTPUT_DIR when that variable is set,
otherwise from OUTPUT_DIR, and otherwise it falls back to /output. The folder
is created when it is missing. The program prints the character count to
stderr and asserts the text is between 1 and 280 characters.

## What to expect

The command above produces out/entry.txt. The file holds the sentence encoded
as UTF-8, 104 bytes in total, with no trailing newline: the last byte is the
final period, so the file ends exactly where the sentence ends.
