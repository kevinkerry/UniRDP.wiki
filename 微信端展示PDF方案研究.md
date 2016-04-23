#微信端展示PDF方案研究

##1.原生浏览器支持

Android,IOS 默认都可调用系统的浏览器引擎渲染 Web 页面。
Android 基于 Chrome，IOS基于 Safari，可尝试直接返回pdf文件。

##2.PDFObject 嵌入PDF

利用 PDFOject 嵌入 pdf 进页面，依然需要浏览器的支持，可尝试。

> [PDFObject官网](http://pdfobject.com/)

##3.转化为图片显示（ImageMagick...）

将 PDF 文件在后台转换为图片显示，可最大限度保留 PDF 文件的效果。但是里面的文字不可再进行选择复制。

> [ImageMagick官网](http://www.imagemagick.org/script/index.php)

##4.将 PDF 转换为单页面html

###4.1 PDF2Dom (java)

可将 PDF 转化为单页面，内嵌图片，但效果不理想，且项目多年未更新。

> [PDF2Dom官网](http://cssbox.sourceforge.net/pdf2dom/)

###4.2 pdftohtml, pdf2htmlEX

pdftohtml 可将 pdf 连带图片转换成 html，但不内嵌图片，展示效果理想。（可配置 Tomcat 映射到某一文件夹中，专门存放此类 html）。

	pdftohtml -c -noframes test.pdf test.html	

pdf2htmlEX 应该类似，但是功能应该强大很多，未做深入研究。

> 此类命令依赖于操作系统，暂时只在 Linux 系统尝试过，Windows 下可查找相关程序替代。

<br>

> [man pdftohtml](http://linux.die.net/man/1/pdftohtml)
> 
> [pdf2htmlEX Github](https://github.com/coolwanglu/pdf2htmlEX)

###4.3 jPDFWeb

将 PDF 转换为 SVG/HTML5，基于Java。在主流浏览器中可实现，可做相应研究。

> [jPDFWeb官网](https://www.qoppa.com/pdfhtml/)

##5.mozilla/pdf.js

效果好，由 Firefox 厂商 Mozilla 提供支持。

缺点是利用它主要是一个查看器，依赖于后台转化。而后台利用 NodeJS 编写，不易看懂，需要启动服务，不推荐。

> [pdf.js Github](https://github.com/mozilla/pdf.js)