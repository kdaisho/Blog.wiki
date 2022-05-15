I'm currently working on [frontend-master-script](https://github.com/kdaisho/frontend-masters-script), and it requires performing a text search against a large JSON file. The current file size is already 2KB, and it expects to grow 10x larger than that.

I initially used `for of` loop to do that, and I didn't have any problem. At some point, I noticed that the performance would be an issue when I tried to search against all transcripts provided by frontend masters.

So I switched from `for of` loop to a standard `for` loop, and here's the result.

[node v16.13.1]

```
[FOR OF] took 1.448124885559082 milliseconds
[FOR] took 0.0007910728454589844 milliseconds
[FOR] 1830.583484026522 times faster

[FOR OF] took 1.2059998512268066 milliseconds
[FOR] took 0.0015001296997070312 milliseconds
[FOR] 803.9303877940241 times faster

[FOR OF] took 1.4432921409606934 milliseconds
[FOR] took 0.0015001296997070312 milliseconds
[FOR] 962.1115702479339 times faster

[FOR OF] took 2.0077500343322754 milliseconds
[FOR] took 0.0015840530395507812 milliseconds
[FOR] 1267.4765201685732 times faster

[FOR OF] took 1.311875343322754 milliseconds
[FOR] took 0.0012497901916503906 milliseconds
[FOR] 1049.676459366654 times faster

[FOR OF] took 1.2007079124450684 milliseconds
[FOR] took 0.0010828971862792969 milliseconds
[FOR] 1108.7921620431528 times faster

[FOR OF] took 0.9044580459594727 milliseconds
[FOR] took 0.0006670951843261719 milliseconds
[FOR] 1355.8155825589706 times faster

[FOR OF] took 1.489375114440918 milliseconds
[FOR] took 0.0009169578552246094 milliseconds
[FOR] 1624.256890275611 times faster

[FOR OF] took 1.5917916297912598 milliseconds
[FOR] took 0.001125335693359375 milliseconds
[FOR] 1414.503813559322 times faster

[FOR OF] took 1.5727081298828125 milliseconds
[FOR] took 0.0008749961853027344 milliseconds
[FOR] 1797.3885558583106 times faster

[FOR OF] took 1.6692500114440918 milliseconds
[FOR] took 0.0014162063598632812 milliseconds
[FOR] 1178.6771043771043 times faster

[FOR OF] took 1.5798749923706055 milliseconds
[FOR] took 0.0018749237060546875 milliseconds
[FOR] 842.6342828077314 times faster

[FOR OF] took 1.5537080764770508 milliseconds
[FOR] took 0.0019168853759765625 milliseconds
[FOR] 810.5378109452736 times faster✌️

[FOR OF] took 1.5145411491394043 milliseconds
[FOR] took 0.0007500648498535156 milliseconds
[FOR] 2019.2136045772409 times faster
```

`for` loop is significantly faster than `for of` loop by **1288** times average.

## TL;DR

Performance becomes a bottleneck, or the part of the application is performance-critical; pick `for` loop.

But if it's not the case, stick with `for of` loop. Readability always comes first. We write for humans.
