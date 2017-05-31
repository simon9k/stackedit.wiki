5-31
* 	var extensionSettings = settings.extensionSettings || {};
````
var cnblogs = cnblogs || {} ;
这是确保cnblogs对象，在存在的时候直接用，不存在的时候直接赋值为{}，我们来看看如何利用这个特性来实现Module模式的任意加载顺序：
````