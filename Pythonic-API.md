
The API module exposes a thin wrapper `SwAeController` over the original code to aid ease of use. It allows you to process your first images in about 5 lines of code.

```py
import matplotlib.pyplot as plt
from api import SwAeController
from api.util import tensor_to_PIL

SAE = SwAeController("mountain_pretrained")
SAE.set_tex(IMG_PATH)
SAE.mix_style(IMG_PATH_2, 0.75)

output_image = tensor_to_PIL(SAE.compute()[0])
plt.imshow(output_image)
plt.show()
```
