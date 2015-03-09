##ListView原理与优化
###原理：ListView与Adaptor
ListView的实现离不开Adaptor。可以这么理解：ListView中给出了数据来的时候，View如何实现的具体方式，相当于MVC中的V；而Adaptor提供了相当于MVC中的C，指挥了ListView的数据加载等行为。

提一个问题：假设ListView中有10W个条项，那内存中会缓存10W个吗？答案当然是否定的。那么是如何实现的呢？下面这张图可以清晰地解释其中的原理:<br/>
![ListView原理](/img/android-listview.jpg)