# fangzhangymn-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m fangzhangymn_kit.cli --help
```

```python
from fangzhangymn_kit.core import FangzhangymnTool

tool = FangzhangymnTool()
print(tool)
```

## Layout

```
fangzhangymn_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 fangzhangymn
