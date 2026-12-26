# intelhex-blood: a port of the Python library intelhex in Blood

intelhex-blood is an independent port of part of the Python library [intelhex](https://github.com/python-intelhex/intelhex) 2.3.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: Intel HEX files for microcontrollers. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/formats.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`IntelHex`: loading HEX, binary data and dictionaries, `tobinstr`, `tobinarray`, `tobinfile`, `write_hex_file`, `todict`, `addresses`, `segments`, `minaddr` and `maxaddr`

**Limits:** No access to single bytes with `ih[address]`, no `merge`, `puts`, `gets`, `dump` or `IntelHex16bit`, and none of the command line tools. Part of the gain is a better method: the port keeps blocks of memory, and the original a dictionary with one entry per byte. Error messages are shorter.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/intelhex-blood.git
cd intelhex-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("intelhex")
```

## Tests

3 tests in Blood, and 875 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Turn a HEX file of 64 KB into bytes | 24.3 | 1.02 | 24 times faster |
| Write 64 KB as a HEX file | 25.3 | 0.228 | 111 times faster |
| Read a file with two records | 0.0211 | 0.00902 | 2.3 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can intelhex-blood replace the Python library intelhex?

Only for the part it covers: `IntelHex`: loading HEX, binary data and dictionaries, `tobinstr`, `tobinarray`, `tobinfile`, `write_hex_file`, `todict`, `addresses`, `segments`, `minaddr` and `maxaddr`. No access to single bytes with `ih[address]`, no `merge`, `puts`, `gets`, `dump` or `IntelHex16bit`, and none of the command line tools. Part of the gain is a better method: the port keeps blocks of memory, and the original a dictionary with one entry per byte. Error messages are shorter. For input it does not cover it stops with an error. You build it yourself, and importing intelhex still loads the original.

### Is intelhex-blood faster than intelhex?

In the main task (Turn a HEX file of 64 KB into bytes) this project measured 24.3 ms for the original and 1.02 ms for the Blood version, which is 24 times faster. No measured task was slower.

### Does intelhex-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-3-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
