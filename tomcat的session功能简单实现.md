

2024年9月12日
1:21



要创建一个类似于 Tomcat 的 session 功能，你可以从头实现基本的 session 管理系统。这个过程包括创建、存储、检索和过期会话。下面是一个简化的示例，演示如何用 Java 编写一个基础的 session 管理系统。
1. 设计概要
我们需要实现以下功能：
    1. 创建和存储 session：为每个用户创建唯一的 session ID，并在内存中存储 session 数据。
    2. 管理 session：根据 session ID 查找和更新 session 数据。
    3. 过期处理：定期清理过期的 session。
2. 创建 Session 类
首先，我们创建一个 Session 类来表示每个用户的会话。

```
import java.util.HashMap;
import java.util.Map;
public class Session {
    private String id;
    private Map<String, Object> attributes;
    private long lastAccessedTime;
    private static final long MAX_INACTIVE_INTERVAL = 30 * 60 * 1000; // 30 minutes
public Session(String id) {
        this.id = id;
        this.attributes = new HashMap<>();
        this.lastAccessedTime = System.currentTimeMillis();
    }
public String getId() {
        return id;
    }
public Object getAttribute(String name) {
        return attributes.get(name);
    }
public void setAttribute(String name, Object value) {
        attributes.put(name, value);
        this.lastAccessedTime = System.currentTimeMillis();
    }
public void removeAttribute(String name) {
        attributes.remove(name);
        this.lastAccessedTime = System.currentTimeMillis();
    }
public boolean isExpired() {
        return (System.currentTimeMillis() - lastAccessedTime) > MAX_INACTIVE_INTERVAL;
    }
}
```
3. 创建 SessionManager 类
SessionManager 用于管理所有的 session，包括创建新 session、查找 session 和清理过期的 session。

```
import java.util.Collections;
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
public class SessionManager {
    private static final Map<String, Session> sessions = new ConcurrentHashMap<>();
public static Session createSession() {
        String sessionId = generateSessionId();
        Session session = new Session(sessionId);
        sessions.put(sessionId, session);
        return session;
    }
public static Session getSession(String id) {
        Session session = sessions.get(id);
        if (session != null && session.isExpired()) {
            sessions.remove(id);
            return null;
        }
        return session;
    }
public static void removeSession(String id) {
        sessions.remove(id);
    }
private static String generateSessionId() {
        return Long.toHexString(System.currentTimeMillis()) + "-" + Math.random();
    }
public static void cleanupExpiredSessions() {
        sessions.entrySet().removeIf(entry -> entry.getValue().isExpired());
    }
}
```
4. 示例 Servlet
以下是一个简单的 Servlet 示例，演示如何使用 SessionManager 来处理会话。

```
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
@WebServlet("/session")
public class SessionServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        // 获取或创建 session
        String sessionId = request.getParameter("sessionId");
        Session session = (sessionId != null) ? SessionManager.getSession(sessionId) : null;
        if (session == null) {
            session = SessionManager.createSession();
        }
// 设置响应内容
        response.setContentType("text/html");
        response.getWriter().println("<html><body>");
        response.getWriter().println("<h1>Session ID: " + session.getId() + "</h1>");
        response.getWriter().println("<form action='session' method='post'>");
        response.getWriter().println("<input type='text' name='attribute' placeholder='Attribute Name'/>");
        response.getWriter().println("<input type='text' name='value' placeholder='Value'/>");
        response.getWriter().println("<input type='hidden' name='sessionId' value='" + session.getId() + "'/>");
        response.getWriter().println("<button type='submit'>Set Attribute</button>");
        response.getWriter().println("</form>");
        response.getWriter().println("</body></html>");
    }
@Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        String sessionId = request.getParameter("sessionId");
        Session session = (sessionId != null) ? SessionManager.getSession(sessionId) : null;
        if (session != null) {
            String attributeName = request.getParameter("attribute");
            String value = request.getParameter("value");
            session.setAttribute(attributeName, value);
        }
        response.sendRedirect("session?sessionId=" + (session != null ? session.getId() : ""));
    }
}
```
5. 定期清理过期的 Session
为了清理过期的 session，你可以在应用中定期调用 SessionManager.cleanupExpiredSessions()。在实际应用中，你可以使用定时任务来实现这一点。

```
import java.util.Timer;
import java.util.TimerTask;
public class SessionCleanupScheduler {
    public static void start() {
        Timer timer = new Timer(true);
        timer.scheduleAtFixedRate(new TimerTask() {
            @Override
            public void run() {
                SessionManager.cleanupExpiredSessions();
            }
        }, 0, 5 * 60 * 1000); // 每5分钟清理一次过期会话
    }
}
```
6. 启动清理任务
确保在应用启动时调用 SessionCleanupScheduler.start() 来启动定时清理任务。

java
```
public class AppInitializer {
    public static void main(String[] args) {
        SessionCleanupScheduler.start();
        // 启动你的 web 应用
    }
}
```
总结
    • Session 类：表示会话对象，包含会话 ID、属性、访问时间及过期逻辑。
    • SessionManager 类：管理所有会话，创建、检索和清理过期会话。
    • Servlet 示例：演示如何创建和使用 session。
    • 定时清理：定期清理过期的会话以释放资源。
这个示例提供了一个基本的 session 管理实现，你可以根据实际需要进行扩展和优化。




