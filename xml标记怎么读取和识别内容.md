

2024年9月12日
2:11



### 读取和识别 XML 标记内容在 Java 中通常使用 XML 解析器。Java 提供了几种不同的 XML 解析方式，包括：
1. DOM（Document Object Model）解析：将整个 XML 文档加载到内存中，构建一个树形结构，适合需要随机访问文档的情况。
2. SAX（Simple API for XML）解析：基于事件驱动的解析器，适合处理大文件，内存占用较小。
3. StAX（Streaming API for XML）解析：流式解析器，兼具 DOM 和 SAX 的优点，支持流式读写。
下面将分别演示如何使用 DOM、SAX 和 StAX 解析 XML 文件，并读取和识别 XML 标记内容。
1. 使用 DOM 解析 XML
DOM 解析器将整个 XML 文档加载到内存中，构建一个完整的文档对象模型（DOM），允许程序对文档进行操作。下面是一个简单的 DOM 解析示例：
示例 XML 文件 (config.xml)：

```
<configuration>
    <server>
        <host>localhost</host>
        <port>8080</port>
    </server>
    <database>
        <url>jdbc:mysql://localhost:3306/mydb</url>
        <username>root</username>
        <password>secret</password>
    </database>
</configuration>
DOM 解析代码 (DOMParserExample.java)：
```
```
import org.w3c.dom.*;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import java.io.File;
public class DOMParserExample {
    public static void main(String[] args) {
        try {
            File file = new File("config.xml");
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
            DocumentBuilder builder = factory.newDocumentBuilder();
            Document document = builder.parse(file);
            
            document.getDocumentElement().normalize();
            System.out.println("Root element: " + document.getDocumentElement().getNodeName());
            
            NodeList serverList = document.getElementsByTagName("server");
            for (int i = 0; i < serverList.getLength(); i++) {
                Node node = serverList.item(i);
                if (node.getNodeType() == Node.ELEMENT_NODE) {
                    Element element = (Element) node;
                    System.out.println("Server Host: " + element.getElementsByTagName("host").item(0).getTextContent());
                    System.out.println("Server Port: " + element.getElementsByTagName("port").item(0).getTextContent());
                }
            }
            
            NodeList dbList = document.getElementsByTagName("database");
            for (int i = 0; i < dbList.getLength(); i++) {
                Node node = dbList.item(i);
                if (node.getNodeType() == Node.ELEMENT_NODE) {
                    Element element = (Element) node;
                    System.out.println("Database URL: " + element.getElementsByTagName("url").item(0).getTextContent());
                    System.out.println("Database Username: " + element.getElementsByTagName("username").item(0).getTextContent());
                    System.out.println("Database Password: " + element.getElementsByTagName("password").item(0).getTextContent());
                }
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
2. 使用 SAX 解析 XML
SAX 是一种事件驱动的解析器，它在解析 XML 文档时触发事件，适合处理大型文件。
SAX 解析代码 (SAXParserExample.java)：

```
import org.xml.sax.Attributes;
import org.xml.sax.SAXException;
import org.xml.sax.helpers.DefaultHandler;
import javax.xml.parsers.SAXParser;
import javax.xml.parsers.SAXParserFactory;
import java.io.File;
public class SAXParserExample {
    public static void main(String[] args) {
        try {
            File file = new File("config.xml");
            SAXParserFactory factory = SAXParserFactory.newInstance();
            SAXParser saxParser = factory.newSAXParser();
            DefaultHandler handler = new DefaultHandler() {
                @Override
                public void startElement(String uri, String localName, String qName, Attributes attributes) throws SAXException {
                    System.out.println("Start Element: " + qName);
                }
                
                @Override
                public void characters(char[] ch, int start, int length) throws SAXException {
                    System.out.println("Characters: " + new String(ch, start, length).trim());
                }
                
                @Override
                public void endElement(String uri, String localName, String qName) throws SAXException {
                    System.out.println("End Element: " + qName);
                }
            };
            saxParser.parse(file, handler);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
3. 使用 StAX 解析 XML
StAX 是流式解析 API，允许你以流的方式读取和写入 XML 文件。
StAX 解析代码 (StAXParserExample.java)：

```
import javax.xml.stream.XMLInputFactory;
import javax.xml.stream.XMLStreamConstants;
import javax.xml.stream.XMLStreamReader;
import javax.xml.stream.XMLStreamException;
import java.io.FileInputStream;
public class StAXParserExample {
    public static void main(String[] args) {
        try {
            XMLInputFactory factory = XMLInputFactory.newInstance();
            FileInputStream fis = new FileInputStream("config.xml");
            XMLStreamReader reader = factory.createXMLStreamReader(fis);
            
            while (reader.hasNext()) {
                int event = reader.next();
                switch (event) {
                    case XMLStreamConstants.START_ELEMENT:
                        System.out.println("Start Element: " + reader.getLocalName());
                        break;
                    case XMLStreamConstants.CHARACTERS:
                        if (reader.isWhiteSpace()) break;
                        System.out.println("Characters: " + reader.getText().trim());
                        break;
                    case XMLStreamConstants.END_ELEMENT:
                        System.out.println("End Element: " + reader.getLocalName());
                        break;
                }
            }
            reader.close();
        } catch (XMLStreamException | IOException e) {
            e.printStackTrace();
        }
    }
}
```
### 总结
    • DOM 解析：适用于需要完整加载 XML 文档的场景，支持随机访问文档。
    • SAX 解析：事件驱动的解析器，适用于处理大型文件和内存受限的环境。
    • StAX 解析：流式解析器，兼具 DOM 和 SAX 的优点，适合流式读取和写入 XML 数据。
根据实际需要选择合适的解析方法来读取和识别 XML 文件中的标记和内容。


