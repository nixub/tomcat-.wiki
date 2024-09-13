

2024年9月12日
1:38



Tomcat 监听器的作用
在 Tomcat 中，监听器（Listener） 是用于监听和处理各种事件的组件，常见的事件类型包括：
    • ServletContext 生命周期
    • HttpSession 生命周期
    • ServletRequest 生命周期
监听器的主要作用是在事件触发时执行特定的操作，例如当应用启动或关闭、会话创建或销毁时，监听器可以用来执行资源初始化、清理等任务。
监听器的类型
    1. ServletContextListener: 监听 Web 应用程序的启动和关闭。
    2. HttpSessionListener: 监听会话（session）的创建和销毁。
    3. ServletRequestListener: 监听每次请求的创建和销毁。
监听器的生效时机
    • ServletContextListener：在应用启动时，Tomcat 会加载并调用 contextInitialized() 方法，当应用关闭时，调用 contextDestroyed() 方法。
    • HttpSessionListener：当一个新的 HttpSession 创建或销毁时，触发 sessionCreated() 和 sessionDestroyed() 方法。
    • ServletRequestListener：在每次请求创建和销毁时，分别调用 requestInitialized() 和 requestDestroyed()。
监听器实现原理
在 Tomcat 的生命周期中，特定的事件会自动调用相应的监听器。监听器是基于 Java Servlet 规范实现的，Tomcat 在处理这些生命周期事件时，会自动触发相应的监听器方法。
简单 Demo 实现
1. ServletContextListener 示例
这个监听器会在 Web 应用启动和关闭时执行相应的代码。

```
import javax.servlet.ServletContextEvent;
import javax.servlet.ServletContextListener;
import javax.servlet.annotation.WebListener;
@WebListener
public class MyServletContextListener implements ServletContextListener {
// 应用启动时调用
    @Override
    public void contextInitialized(ServletContextEvent sce) {
        System.out.println("Web 应用启动: " + sce.getServletContext().getContextPath());
    }
// 应用关闭时调用
    @Override
    public void contextDestroyed(ServletContextEvent sce) {
        System.out.println("Web 应用关闭: " + sce.getServletContext().getContextPath());
    }
}
```
2. HttpSessionListener 示例
监听 session 的创建和销毁。

```
import javax.servlet.http.HttpSessionEvent;
import javax.servlet.http.HttpSessionListener;
import javax.servlet.annotation.WebListener;
@WebListener
public class MyHttpSessionListener implements HttpSessionListener {
// 会话创建时调用
    @Override
    public void sessionCreated(HttpSessionEvent se) {
        System.out.println("Session 创建: " + se.getSession().getId());
    }
// 会话销毁时调用
    @Override
    public void sessionDestroyed(HttpSessionEvent se) {
        System.out.println("Session 销毁: " + se.getSession().getId());
    }
}
```
3. ServletRequestListener 示例
监听请求的创建和销毁。

```
import javax.servlet.ServletRequestEvent;
import javax.servlet.ServletRequestListener;
import javax.servlet.annotation.WebListener;
@WebListener
public class MyServletRequestListener implements ServletRequestListener {
// 请求创建时调用
    @Override
    public void requestInitialized(ServletRequestEvent sre) {
        System.out.println("请求创建: " + sre.getServletRequest().getRemoteAddr());
    }
// 请求销毁时调用
    @Override
    public void requestDestroyed(ServletRequestEvent sre) {
        System.out.println("请求销毁: " + sre.getServletRequest().getRemoteAddr());
    }
}
```
配置监听器
使用注解 @WebListener 可以让监听器自动注册生效，Tomcat 在启动时会自动扫描这些注解并注册监听器。
也可以在 web.xml 中手动配置监听器：

```XML
<listener>
    <listener-class>com.example.MyServletContextListener</listener-class>
</listener>
<listener>
    <listener-class>com.example.MyHttpSessionListener</listener-class>
</listener>
<listener>
    <listener-class>com.example.MyServletRequestListener</listener-class>
</listener>
```
测试步骤
    1. 将上面的监听器类放入你的项目中。
    2. 部署到 Tomcat 上运行 Web 应用。
    3. 观察控制台输出：
        ○ 当应用启动时，会输出 Web 应用启动 信息。
        ○ 当创建新会话时，输出 Session 创建 信息。
        ○ 每次请求到来和结束时，会输出 请求创建 和 请求销毁 信息。
## 总结
    • 监听器 在 Web 应用中用于监听特定事件（如应用启动、会话创建等），并根据事件执行特定操作。
    • 在 Tomcat 启动时或相应事件发生时，监听器会自动生效，执行指定的生命周期方法（如 contextInitialized()、sessionCreated()）。
    • 监听器的配置可以通过注解或 web.xml 文件。
