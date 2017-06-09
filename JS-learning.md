6-9
* eventMgr.js
    * extensionList: 从arguments中获取prototype是Extension的，组成一个array；
    * eventListenerListMap：通过addEventHook，给每个event，建立一个array，链接上对应要响应该event的函数（属于某天object的）；
    * eventMgr一大堆函数，是由其它类给加上的，？？？

5-31
* 	var extensionSettings = settings.extensionSettings || {};
````
var cnblogs = cnblogs || {} ;
这是确保cnblogs对象，在存在的时候直接用，不存在的时候直接赋值为{}，我们来看看如何利用这个特性来实现Module模式的任意加载顺序：
````