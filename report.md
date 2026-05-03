# SEEM3650 Practical Exam Report

## Student Info
- Student ID ends in: 337
- XYZ mod 4 = 1 → Fixed Heads=5, varied Layers ∈ {2,3,5,7}
- XYZ mod 2 = 1 → Python code for Step 4

---

## Step 2: Shakespeare Character-level Model

### Generated Samples (First 5 Lines)
```
KING RICHARD II:
Shall I be that set up your hands to my comfort?

DUKE OF YORK:
Then be petition enjoy'd my tents,
And I must be so too with me:
```

---

## Step 3: Model Architecture Exploration

### Configurations Tested
XYZ = 337, XYZ mod 4 = 1 → Fixed Heads=5, varied Layers ∈ {2,3,5,7}

| Layers | Heads | n_embd | Val Loss at Iter 5000 | Parameters | Device |
|--------|-------|--------|----------------------|------------|--------|
| 2 | 5 | 400 | 1.4970 | 3.87M | GPU |
| 3 | 5 | 400 | 1.4891 | 5.79M | GPU |
| 5 | 5 | 400 | 1.7358 | 9.63M | CPU* |
| 7 | 5 | 400 | 1.8088 | 13.47M | CPU* |

*CPU runs used batch_size=12, block_size=64 due to Colab GPU limits

### Best Result
- **Lowest validation loss: 1.4891**
- **Best settings: 3 layers, 5 heads, n_embd=400**

### Analysis
- GPU runs (2, 3 layers) showed better convergence with lower loss
- CPU runs (5, 7 layers) had higher loss due to smaller batch size and block size
- The optimal architecture for this dataset appears to be 3 layers with 5 heads

Plot saved in `figures/architecture_comparison.png`

---

## Step 4: Code Generation

### Dataset Info
- Type: Python code from GitHub (CPython standard library)
- Files: abc.py, os.py, json/__init__.py, re.py, collections/__init__.py, itertools.py, functools.py, typing.py
- Vocab size: 97
- Token count: >100,000

### Training Config
- n_layer=4, n_head=4, n_embd=128
- Parameters: 0.80M
- Iterations: 500
- Final val loss: 1.3559
- Device: CPU

### Generated Samples (First 20 Lines)
```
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

### Favorite Coherent Snippet
```
    @cepted >> base
    # if Papper in type are specifible thowed file dispatchutame as dictionary for the canted stripiary_here function the members.
    Use an parameter is a single caching to then match bases amess equerend class ABCViewar JS! anjoin.

    Foo[[T] roots c
    # Note allonk the count the are rroot the type checkers elre TypeError.
```

