# treys-blood: a port of the Python library treys in Blood

treys-blood is an independent port of part of the Python library [treys](https://github.com/ihendley/treys) 0.1.8 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: ranking poker hands of 5 to 7 cards. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/algorithms.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`Evaluator`, `PLOEvaluator` and the parts of `Card` that make and name cards

**Limits:** No `Deck`, `hand_summary` or coloured cards. Ranks are computed instead of looked up, so an evaluator is ready at once. `evaluate_many` is an extra that treys does not have.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/treys-blood.git
cd treys-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("treys")
```

## Tests

4 tests in Blood, and 418 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 200 hands of 7 cards | 2.67 | 0.701 | 3.8 times faster |
| 200 hands of 5 cards | 0.153 | 0.554 | 3.6 times slower |
| 200 Omaha hands | 10.6 | 1.09 | 9.7 times faster |
| 200 hands of 7 cards with the extra batch function | 2.66 | 0.172 | 15 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can treys-blood replace the Python library treys?

Only for the part it covers: `Evaluator`, `PLOEvaluator` and the parts of `Card` that make and name cards. No `Deck`, `hand_summary` or coloured cards. Ranks are computed instead of looked up, so an evaluator is ready at once. `evaluate_many` is an extra that treys does not have. For input it does not cover it stops with an error. You build it yourself, and importing treys still loads the original.

### Is treys-blood faster than treys?

In the main task (200 hands of 7 cards) this project measured 2.67 ms for the original and 0.701 ms for the Blood version, which is 3.8 times faster. 1 of the 4 measured tasks was slower.

### Does treys-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
