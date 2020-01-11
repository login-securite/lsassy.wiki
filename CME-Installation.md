# Installation

* Install **lsassy**
* Download [lsassy CrackMapExec module](https://raw.githubusercontent.com/Hackndo/lsassy/master/cme/lsassy.py)
* Copy `lsassy.py` in `[CrackMapExec Path]/cme/modules`
* Reinstall CrackMapExec using python2.7 `python setup.py install`

```bash
python3 -m pip install lsassy
wget https://raw.githubusercontent.com/Hackndo/lsassy/master/cme/lsassy.py
cp lsassy.py /opt/CrackMapExec/cme/modules/
cd /opt/CrackMapExec
python setup.py install
```