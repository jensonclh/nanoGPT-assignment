SEEM3650 Practical Exam Report

Student Info
- Last 3 digits: 337
- XYZ mod 4 = 1 → fixed heads = 5, layers = 2, 3, 5, 7
- XYZ mod 2 = 1 → Python dataset

---

Step 2

First 5 lines of generated Shakespeare sample:

```text
KING RICHARD II:
Shall I be that set up your hands to my comfort?

DUKE OF YORK:
Then be petition enjoy'd my tents,
And I must be so too with me:
```

---

Step 3

I tested the following settings:

| Layers | Heads | Loss at iter 5000 | Device |
| 2      | 5     | 1.4970            | GPU    |
| 3      | 5     | 1.4891            | GPU    |
| 5      | 5     | 1.7358            | CPU    |
| 7      | 5     | 1.8088            | CPU    |

Best result:
- lowest loss = 1.4891 (3 layers, 5 heads)

Notes:
- 2 and 3 layer runs (GPU) performed better  
- 5 and 7 layer runs (CPU) gave higher loss due to smaller batch size and block size  
- 3 layers worked best in this case  

Plot saved at:
```
figures/architecture_comparison.png
```

---

Step 4

Dataset:
- Python code from CPython standard library  

Files used:
- abc.py  
- os.py  
- json/init.py  
- re.py  
- collections/init.py  
- itertools.py  
- functools.py  
- typing.py  

Dataset information:
- Vocab size: 97  
- Token count: >100,000  

Training setting:
- n_layer = 4  
- n_head = 4  
- n_embd = 128  
- Iterations = 500  
- Final validation loss = 1.3559  
- Device: CPU  

First 20 lines of generated sample:

```text
__abc_cache:
 '__madulable', __module__',
__lact__ regt)

__slotsing__ = ()
__replace_in(self):
     return self.__class__(self, other)

def __init__(self, item):
    if cls.__origimal__ == NOp s:
          primip = proqueError:
           return self._module()
        return self.data.key(self.__class__(self, *args):
     return self

def parameters(self, key):
    """Returnumerated in path path nofgerate for yout in attr strs to rurner e
```

Favorite snippet:

```text
@cepted >> base
# if Papper in type are specifible thowed file dispatchutame as dictionary for the canted stripiary_here function the members.
Use an parameter is a single caching to then match bases amess equerend class ABCViewar JS! anjoin.

Foo[[T] roots c
# Note allonk the count the are rroot the type checkers elre TypeError.
```
