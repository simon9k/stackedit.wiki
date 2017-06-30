* 6.30
   * 整体操作使用流程
      * 编写MD（包括实时预览）
      * 实时预览（即试答题，可以随时答，随时试判题，与全屏预览一样，还更强大，以帮助调试修改试题）
      * 全屏预览（**stackedit的Viwer为什么是独立页面，为什么不edit页面进行toggle？）
      
   * Answer extension（js包，包括完整的converter返回（如何构造html），以及后续答题输入控制/判题处理逻辑；
      * 解析特征字符串
      * 构造answer
      * 构造input（包括onchange连接）
      * onchange判题处理
````
类似下面code方式，对answer的Item均关联的相关代码，下列代码可以及时进行输入控制提示/秒判
     this.summaryMenuItem.onclick = function() {
  241        dom.reporter.className = dom.reporter.className.replace(/ showDetails/g, '');
  242      };
````



* 6.29
    * sublime 真快/好用
    * todo
       * 试题View（即pageDown生成的html）中，仅插入<input></input> onchange的指定连接脚本（即不包括处理过程脚本），处理过程脚本，在其它地方
       * Answer的处理：
          * <input>的格式化（字符数及长度/字符类型/多行等）；
          * 评判处理（一个单独的extension？，带button/浮动panel）：批阅（启动答题/评判正确/提交）对应的script，即批改答案；
          * 开始答题(previewer)：访问MD文件，构造answer数组，插入<script>-->展示html

* coding yet
    * 修改了htmlSanitizer.js, 允许<input> block; whitelist
    * 修改emailConverter.js, 用作测试特征项目的输入（特征项目即：答案）