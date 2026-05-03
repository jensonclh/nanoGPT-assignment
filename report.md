SEEM3650 Practical Exam Report

- Last 3 digits: 337
- XYZ mod 4 = 1, so I fixed heads = 5 and tested layers = 2, 3, 5, 7
- XYZ mod 2 = 1, so I used Python code for Step 4

Step 2

First 5 lines of generated Shakespeare sample:
KING RICHARD II:
Shall I be that set up your hands to my comfort?
DUKE OF YORK:
Then be petition enjoy'd my tents,
And I must be so too with me:

Step 3

I tested these settings:
Layers |	Heads	| Loss at iter 5000 |	Device
2 |	5 | 1.4970	| GPU
3	|	5	|	1.4891	|	GPU
5	|	5	|	1.7358	|	CPU
7	|	5	|	1.8088	|	CPU

The best result was 3 layers and 5 heads, with validation loss 1.4891.

For the 5-layer and 7-layer runs, I used CPU with smaller batch size and block size because of Colab GPU limits. These runs gave higher loss. In my results, 3 layers worked best.

The plot is saved at:
figures/architecture_comparison.png

Step 4

I used Python code from the CPython standard library for the code generation dataset.

Files used:
abc.py
os.py
json/init.py
re.py
collections/init.py
itertools.py
functools.py
typing.py

Dataset information:
Vocab size: 97
Token count: >100,000

Training setting:
n_layer = 4
n_head = 4
n_embd = 128
Iterations = 500
Final validation loss = 1.3559

First 20 lines of generated sample:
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
Favorite snippet:
@cepted >> base
# if Papper in type are specifible thowed file dispatchutame as dictionary for the canted stripiary_here function the members.
Use an parameter is a single caching to then match bases amess equerend class ABCViewar JS! anjoin.

Foo[[T] roots c
# Note allonk the count the are rroot the type checkers elre TypeError.
Device = CPU

First 20 lines of generated sample:
