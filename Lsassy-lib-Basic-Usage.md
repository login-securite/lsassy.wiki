# Basic Usage

**lsassy** can be imported in you scripts to get credentials

```python
from lsassy.core import Lsassy

lsassy = Lsassy(hostname="192.168.1.122", username="pixis", domain="adsec.local", password="h4cknd0")
credentials = lsassy.get_credentials()
for credential in credentials:
    print("Do some stuff")
```