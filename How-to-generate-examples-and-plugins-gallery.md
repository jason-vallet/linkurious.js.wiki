**Work in progress**

* [examples gallery](https://rawgit.com/Linkurious/linkurious.js/develop/examples/index.html)
* [plugins gallery](https://rawgit.com/Linkurious/linkurious.js/develop/plugins/list.html)

![image](https://cloud.githubusercontent.com/assets/1469823/9306352/0fae0064-44f8-11e5-87d2-5d853fefad08.png)


Code to generate examples screenshots

**screencaps** (with python and selenium)
```python
from selenium import webdriver
import time, re, os.path

driver = webdriver.Firefox()
driver.get("http://127.0.0.1:8000/examples")
l = driver.find_elements_by_tag_name('a')
l = [x.get_attribute('href') for x in l]
l = [x for x in l if x.endswith('.html')]
for a in l:
	name = a.split('/')[-1].replace('.html','')
	print(name)
	driver.get(a)
	time.sleep(4)
	driver.save_screenshot('screens/{}.png'.format(name))
driver.quit()
```

**resize and crop** (with imagemagick)
```
mogrify -resize '320x320^' -gravity center -crop '320x320+0+0' screens/*
```

## Plugins 
![image](https://cloud.githubusercontent.com/assets/1469823/9356999/b5e1d20c-4684-11e5-959c-e75c40ea9273.png)