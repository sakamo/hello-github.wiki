＃　プログラミングの知識のなく　退屈なことはPythonにやらせよう　を試して　出会ったメッセージをメモします

## 2.8 モジュールをインポートする

import random

for i in range(5):

    print(random,randint(1,10))

## エラーメッセージ

---------------------------------------------------------------------------
NameError                                 Traceback (most recent call last)
<ipython-input-3-ac7a2d32d05e> in <module>()
      1 import random
      2 for i in range(5):
----> 3     print(random,randint(1,10))

NameError: name 'randint' is not defined