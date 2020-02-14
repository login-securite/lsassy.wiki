# Installation

* Install **lsassy**

## Python2

* Download [lsassy CrackMapExec module](https://raw.githubusercontent.com/Hackndo/lsassy/master/cme/lsassy.py)
* Copy `lsassy.py` in `[CrackMapExec Path]/cme/modules`
* Reinstall CrackMapExec using python2.7 `python setup.py install`

```bash
python3 -m pip install lsassy
wget https://raw.githubusercontent.com/Hackndo/lsassy/master/cme/lsassy.py
cp lsassy.py /opt/CrackMapExec/cme/modules/
cd /opt/CrackMapExec
python2.7 setup.py install
```

## Python3

* Download [lsassy3 CrackMapExec module](https://raw.githubusercontent.com/Hackndo/lsassy/master/cme/lsassy3.py)
* Copy `lsassy3.py` in `[CrackMapExec Path]/cme/modules`
* Reinstall CrackMapExec using python3 `python setup.py install`

```bash
python3 -m pip install lsassy
wget https://raw.githubusercontent.com/Hackndo/lsassy/master/cme/lsassy3.py
cp lsassy3.py /opt/CrackMapExec/cme/modules/
cd /opt/CrackMapExec
python3 setup.py install
```