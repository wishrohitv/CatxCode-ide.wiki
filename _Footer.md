## how to run pyjnius code on android


```py
from jnius import autoclass

version = autoclass("android.os.Build$VERSION")
base_os = version.BASE_OS
print(base_os)
```

***Warning this project is still in underdevelopment***