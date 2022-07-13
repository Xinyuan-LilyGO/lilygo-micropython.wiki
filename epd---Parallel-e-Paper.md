该模块为并口墨水屏提供驱动接口。目前支持的墨水屏显示器有ED047TC1。相关产品有[TTGO T5-4.7 Inch E-paper](https://www.aliexpress.com/item/1005002006058892.html).

Example usage:

文本显示：

```python
from epd import EPD47

e = EPD47()
e.power(True)
e.clear()
e.text("hello world", 100, 100, font_size=9)
e.text("hello world", 100, 120, font_size=12)
e.text("hello world", 100, 150, font_size=18)
e.text("hello world", 100, 190, font_size=24)

del e
```

jpeg图像显示：

```python
from epd import EPD47
from random import randint
from time import sleep

e = EPD47()

e.power(True)
e.clear()

x = randint(0, 960-200)
y = randint(0, 540-200)
e.jpeg("/logo.jpeg", x, y)
sleep(1)
e.jpeg("/cat.jpg", 0, 0)
sleep(1)
```