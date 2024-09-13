容器的前提

以http协议为 接收发信息，编解码

遵循这个协议，接收方可以通过 收到的字节信息解析 为
有规律的 格式信息体。（相似的的有数据库 服务器和其对应的驱动，jdbc就是 Java语言留给数据库厂商实现的接口，厂商用Java写的客户端就是 MySQL驱动包，mysql-connector-java-8.0.29.jar 。但凡使用Java语言开发的应用，要和数据库服务器进行交互，就要引入此类 Java标签的数据库驱动，引用到所有开发语言都类似。再发散远一点 ，显卡驱动也是 处理器不能直接调度显卡，得通过信息发到驱动，驱动进行信息处理后，驱动把字节信息发给显卡，显卡解析出来来调动显卡的线程，显存运行。所以虽然一些品牌的硬件参数虽然好看，显存大，但驱动没处理好，硬件优势发挥不出来，没有验证，纯属瞎猜）
比如
Tomcat等类似web容器， 可以把浏览器发来的二进制信息解析 HttpServletRequest 对象。
http的请求基本结构，其它编程语言要接收并解析 也会生成一个本语言能 控制读取的实例
（具体为 先确定网络协议  -> 编程语言约定接口 Java Servlet API -> 使用方去做具体接口实现，比如Tomcat，websphere 等web容器。-> 下游 生产生活中的  业务功能开发方，俗称接口开发 ，接收参数 ，加个数据，返回数据 ）

HTTP 协议
GET /path/resource HTTP/1.1        # 请求行 (Request Line)
Host: [www.example.com](http://www.example.com/)              # 请求头 (Headers)
User-Agent: Mozilla/5.0
Content-Type: application/json
Content-Length: 56                 # 空行

{"key":"value"}                    # 请求体 (Body) (在 POST、PUT 等请求中)
Tomcat 实现javax的servlet api接口 中对应的类对象结构
[HttpServletRequest](onenote:#Web%20%E5%AE%B9%E5%99%A8&section-id={D4C4097F-02C9-41B7-8425-C06E83A54935}&page-id={533FACFC-D089-474F-8A57-5B5A83345D32}&object-id={366EC959-23D0-4F72-B511-49AF32E1715E}&DD&base-path=https://d.docs.live.net/50eb326455cc6582/%E6%96%87%E6%A1%A3/buxin/%E7%BD%91%E7%BB%9C.one)






总而言之，你要做一个web容器 必须实现以下几个基本功能，各家厂商的 web容器虽有小的不同，基本功能都是一样的。


实现Servlet api，解析处理请求，返回响应结果
Servlet 生命周期管理 (Servlet Lifecycle Management)
Web 容器必须实现 Servlet 规范，并负责管理 Servlet 的整个生命周期，包括：
[tomcat的请求处理是怎么实现的，写一个简单demo实现](onenote:#tomcat%E7%9A%84%E8%AF%B7%E6%B1%82%E5%A4%84%E7%90%86%E6%98%AF%E6%80%8E%E4%B9%88%E5%AE%9E%E7%8E%B0%E7%9A%84%EF%BC%8C%E5%86%99%E4%B8%80%E4%B8%AA%E7%AE%80%E5%8D%95demo%E5%AE%9E%E7%8E%B0&section-id={D4C4097F-02C9-41B7-8425-C06E83A54935}&page-id={58A01CA3-9E86-4A34-83B9-3F259F0EAC7A}&end&base-path=https://d.docs.live.net/50eb326455cc6582/%E6%96%87%E6%A1%A3/buxin/%E7%BD%91%E7%BB%9C.one)
	
过滤器
可以更具URL 找到服务器资源，或者屏蔽一些请求
[tomcat的过滤器机制简单实现](onenote:#tomcat%E7%9A%84%E8%BF%87%E6%BB%A4%E5%99%A8%E6%9C%BA%E5%88%B6%E7%AE%80%E5%8D%95%E5%AE%9E%E7%8E%B0&section-id={D4C4097F-02C9-41B7-8425-C06E83A54935}&page-id={ED25AE7F-200A-45AC-9DA0-8B04104EDA77}&end&base-path=https://d.docs.live.net/50eb326455cc6582/%E6%96%87%E6%A1%A3/buxin/%E7%BD%91%E7%BB%9C.one)

Session 机制
管理会话
[写一个tomcat类似的session功能](onenote:#%E5%86%99%E4%B8%80%E4%B8%AAtomcat%E7%B1%BB%E4%BC%BC%E7%9A%84session%E5%8A%9F%E8%83%BD&section-id={D4C4097F-02C9-41B7-8425-C06E83A54935}&page-id={059A325F-A667-4A38-9BD2-ABCA97078D22}&end&base-path=https://d.docs.live.net/50eb326455cc6582/%E6%96%87%E6%A1%A3/buxin/%E7%BD%91%E7%BB%9C.one)

资源管理 
[import java.io.*;](onenote:#Web%20%E5%AE%B9%E5%99%A8&section-id={D4C4097F-02C9-41B7-8425-C06E83A54935}&page-id={533FACFC-D089-474F-8A57-5B5A83345D32}&object-id={A3DFA950-5214-4252-9D10-59FB486E58CF}&DC&base-path=https://d.docs.live.net/50eb326455cc6582/%E6%96%87%E6%A1%A3/buxin/%E7%BD%91%E7%BB%9C.one)简单实现 一个静态文件服务器

Servlet 生命周期管理 
Servlet 生命周期管理简单demo实现 [import javax.servlet.*;](onenote:#Web%20%E5%AE%B9%E5%99%A8&section-id={D4C4097F-02C9-41B7-8425-C06E83A54935}&page-id={533FACFC-D089-474F-8A57-5B5A83345D32}&object-id={CF3BF9C9-9B67-4E4C-864D-7F36C390B76C}&D0&base-path=https://d.docs.live.net/50eb326455cc6582/%E6%96%87%E6%A1%A3/buxin/%E7%BD%91%E7%BB%9C.one)
目的：初始化和销毁的过程是为了优化资源的使用和提升性能，同时确保系统在不同阶段能够处理资源的准备和清理工作。
容器重启，应用停止时会调用detroy接口，

最原始的处理逻辑，一个路径 /hello，对应一个servlet 对象。请求来的时候 判断是否存在单例（懒加载），没有就新建，存在，就通过其中的service()方法判断是执行doget 还是dopost，springmvc 彻底简化了他。


多线程和nio,占用 一个端口，处理连接，业界的netty,nio模型，
也是最复杂的，多路复用，怎么使消息体占用空间小，怎么解决粘包粘包，自己定义字节的编解码规则。
多线程，线程池，，字节流，线程安全，锁机制

监听器机制，监听 请求，会话状态 ，容器状态，servlet状态，请求的转态，销毁还是其它处理
[tomcat监听器的](onenote:#tomcat%E7%9B%91%E5%90%AC%E5%99%A8%E7%9A%84%E4%BD%9C%E7%94%A8%EF%BC%8C%E5%9C%A8%E4%BB%80%E4%B9%88%E6%97%B6%E5%80%99%E7%94%9F%E6%95%88%EF%BC%8C%E7%9B%91%E5%90%AC%E5%99%A8%20%E6%98%AF%E6%80%8E%E4%B9%88%E5%AE%9E%E7%8E%B0%E7%9A%84%EF%BC%8C%E5%86%99%E4%B8%80%E4%B8%AA%E7%AE%80%E5%8D%95demo%E5%AE%9E%E7%8E%B0&section-id={D4C4097F-02C9-41B7-8425-C06E83A54935}&page-id={55AEE80B-07F7-4448-96E2-73BF3899B97F}&end&base-path=https://d.docs.live.net/50eb326455cc6582/%E6%96%87%E6%A1%A3/buxin/%E7%BD%91%E7%BB%9C.one)简单使用
[监听器功能 是怎么实现的，写一个简单demo实现](onenote:#%E7%9B%91%E5%90%AC%E5%99%A8%E5%8A%9F%E8%83%BD%20%E6%98%AF%E6%80%8E%E4%B9%88%E5%AE%9E%E7%8E%B0%E7%9A%84%EF%BC%8C%E5%86%99%E4%B8%80%E4%B8%AA%E7%AE%80%E5%8D%95demo%E5%AE%9E%E7%8E%B0&section-id={D4C4097F-02C9-41B7-8425-C06E83A54935}&page-id={85382440-5A28-4574-8131-162BC8EEB565}&end&base-path=https://d.docs.live.net/50eb326455cc6582/%E6%96%87%E6%A1%A3/buxin/%E7%BD%91%E7%BB%9C.one)
[怎么监听某个目录，并自动解压war包，热加载机制的实现呢](onenote:#%E6%80%8E%E4%B9%88%E7%9B%91%E5%90%AC%E6%9F%90%E4%B8%AA%E7%9B%AE%E5%BD%95%EF%BC%8C%E5%B9%B6%E8%87%AA%E5%8A%A8%E8%A7%A3%E5%8E%8Bwar%E5%8C%85%EF%BC%8C%E7%83%AD%E5%8A%A0%E8%BD%BD%E6%9C%BA%E5%88%B6%E7%9A%84%E5%AE%9E%E7%8E%B0%E5%91%A2&section-id={D4C4097F-02C9-41B7-8425-C06E83A54935}&page-id={564E9DEC-070C-4AD2-86B7-9F1EEE0F23A6}&end&base-path=https://d.docs.live.net/50eb326455cc6582/%E6%96%87%E6%A1%A3/buxin/%E7%BD%91%E7%BB%9C.one)

热加载机制，jsp文件更改了，重新加载这个jsp
[热加载机制的实现呢，当jsp文件更新了](onenote:#%E7%83%AD%E5%8A%A0%E8%BD%BD%E6%9C%BA%E5%88%B6%E7%9A%84%E5%AE%9E%E7%8E%B0%E5%91%A2%EF%BC%8C%E5%BD%93jsp%E6%96%87%E4%BB%B6%E6%9B%B4%E6%96%B0%E4%BA%86&section-id={D4C4097F-02C9-41B7-8425-C06E83A54935}&page-id={03021ECA-F22B-479D-8839-6C09567DDE79}&end&base-path=https://d.docs.live.net/50eb326455cc6582/%E6%96%87%E6%A1%A3/buxin/%E7%BD%91%E7%BB%9C.one)


读取规则并解析demo
[xml标记怎么读取和识别内容](onenote:#xml%E6%A0%87%E8%AE%B0%E6%80%8E%E4%B9%88%E8%AF%BB%E5%8F%96%E5%92%8C%E8%AF%86%E5%88%AB%E5%86%85%E5%AE%B9&section-id={D4C4097F-02C9-41B7-8425-C06E83A54935}&page-id={D4E998F4-C734-488E-BCAE-8E3D9986DA08}&end&base-path=https://d.docs.live.net/50eb326455cc6582/%E6%96%87%E6%A1%A3/buxin/%E7%BD%91%E7%BB%9C.one)


应用开发必不可少的 测试单元 和健全日志，异常抛出等

[通过前台页面拖拉拽动态生成样式文件](onenote:#%E9%80%9A%E8%BF%87%E5%89%8D%E5%8F%B0%E9%A1%B5%E9%9D%A2%E6%8B%96%E6%8B%89%E6%8B%BD%E5%8A%A8%E6%80%81%E7%94%9F%E6%88%90%E6%A0%B7%E5%BC%8F%E6%96%87%E4%BB%B6&section-id={D4C4097F-02C9-41B7-8425-C06E83A54935}&page-id={610F7074-780E-481E-A403-8BEDE80A43ED}&end&base-path=https://d.docs.live.net/50eb326455cc6582/%E6%96%87%E6%A1%A3/buxin/%E7%BD%91%E7%BB%9C.one)
[报表工具，自定义的样式文件怎么解析出来的，还可以生成多级表头的Excel文件，数据还可动态落到指定位置](onenote:#%E6%8A%A5%E8%A1%A8%E5%B7%A5%E5%85%B7%EF%BC%8C%E8%87%AA%E5%AE%9A%E4%B9%89%E7%9A%84%E6%A0%B7%E5%BC%8F%E6%96%87%E4%BB%B6%E6%80%8E%E4%B9%88%E8%A7%A3%E6%9E%90%E5%87%BA%E6%9D%A5%E7%9A%84%EF%BC%8C%E8%BF%98%E5%8F%AF%E4%BB%A5%E7%94%9F%E6%88%90%E5%A4%9A%E7%BA%A7%E8%A1%A8%E5%A4%B4%E7%9A%84Excel%E6%96%87%E4%BB%B6%EF%BC%8C%E6%95%B0%E6%8D%AE%E8%BF%98%E5%8F%AF%E5%8A%A8%E6%80%81%E8%90%BD%E5%88%B0%E6%8C%87%E5%AE%9A%E4%BD%8D%E7%BD%AE&section-id={D4C4097F-02C9-41B7-8425-C06E83A54935}&page-id={16882F9B-EE26-4D3F-B0F7-C4EA8065D6C5}&end&base-path=https://d.docs.live.net/50eb326455cc6582/%E6%96%87%E6%A1%A3/buxin/%E7%BD%91%E7%BB%9C.one)
