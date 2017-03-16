# Scratch Pad
## Config Parsing

```python
from configparser import ConfigParser

config = ConfigParser()
config.read('ofx.cfg')

def find_in_config(config, key, value):
    """Find section."""

    for section in config.sections():
        if config.get(section=section, option='key') == value:
            return dict(config.items(section))

    return None
```