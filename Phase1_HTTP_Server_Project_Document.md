# Phase 1: Multi-Threaded HTTP Server in Java

## Table of Contents
1. [Project Overview](#project-overview)
2. [Learning Objectives](#learning-objectives)
3. [Technical Concepts](#technical-concepts)
4. [Technology Stack](#technology-stack)
5. [Project Requirements](#project-requirements)
6. [Core Features](#core-features)
7. [System Architecture](#system-architecture)
8. [Implementation Plan](#implementation-plan)
9. [Development Phases](#development-phases)
10. [Testing Strategy](#testing-strategy)
11. [Performance Optimization](#performance-optimization)
12. [Learning Resources](#learning-resources)
13. [Code Structure](#code-structure)
14. [Deployment & Demo](#deployment--demo)
15. [Troubleshooting](#troubleshooting)

---

## Project Overview

### What You'll Build
A **multi-threaded HTTP Server from scratch in Java** that can handle multiple concurrent client connections. This server will implement core HTTP/1.1 protocol features without relying on high-level frameworks like Spring Boot.

### Why This Project?
- **Foundations Matter**: Understanding HTTP at the protocol level is crucial for any backend engineer
- **Concurrency Skills**: Learn to manage multiple threads safely and efficiently
- **Low-Level Networking**: Work directly with sockets and I/O operations
- **Resume Impact**: Demonstrates you understand systems beyond typical CRUD applications
- **Bridge Project**: Perfect foundation before moving to distributed systems

### Project Duration
**2-3 weeks** of active development (20-40 hours)

### Difficulty Level
**Intermediate** - Requires understanding of networking concepts and multithreading

---

## Learning Objectives

By completing this project, you will:

### Core Competencies
- [ ] Understand HTTP/1.1 protocol in depth
- [ ] Implement TCP socket programming in Java
- [ ] Master thread management and synchronization
- [ ] Design and implement request/response parsing
- [ ] Handle concurrent client connections safely
- [ ] Implement routing and request handling
- [ ] Understand connection pooling and resource management
- [ ] Learn performance profiling and optimization

### Advanced Skills
- [ ] Implement Keep-Alive connections
- [ ] Handle chunked transfer encoding
- [ ] Manage connection timeouts and edge cases
- [ ] Benchmark server performance
- [ ] Deploy and stress-test the server

---

## Technical Concepts

### 1. HTTP/1.1 Protocol Basics

#### Request Format
```
METHOD /path?query=value HTTP/1.1
Host: example.com
Content-Type: application/json
Content-Length: 42
Connection: keep-alive

[Body - optional]
```

#### Response Format
```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1234
Connection: keep-alive

[Body]
```

#### HTTP Methods to Support
- **GET** - Retrieve resources
- **POST** - Submit data
- **PUT** - Update resources (optional for Phase 1)
- **DELETE** - Delete resources (optional for Phase 1)
- **HEAD** - Like GET but no body

#### Status Codes to Implement
- **2xx Success**
  - 200 OK
  - 201 Created
  - 204 No Content

- **3xx Redirection**
  - 301 Moved Permanently
  - 302 Found
  - 304 Not Modified

- **4xx Client Error**
  - 400 Bad Request
  - 404 Not Found
  - 405 Method Not Allowed

- **5xx Server Error**
  - 500 Internal Server Error
  - 501 Not Implemented

#### Headers to Support (Minimum)
- **Host** - Server name and port
- **Content-Type** - Media type of body
- **Content-Length** - Size of body
- **Connection** - keep-alive or close
- **Cache-Control** - Caching directives
- **Date** - Response date
- **Server** - Server identification

### 2. Socket Programming

#### TCP Sockets Overview
```
Server Side:
1. Create ServerSocket(port)
2. Listen for incoming connections
3. Accept connection -> Socket
4. Read from Socket InputStream
5. Write to Socket OutputStream
6. Close Socket when done

Client Side:
1. Create Socket(host, port)
2. Get input/output streams
3. Send request
4. Read response
5. Close Socket
```

#### Java Socket Classes
- **ServerSocket** - Listens for incoming TCP connections
- **Socket** - Represents a TCP connection
- **InputStream/OutputStream** - Read/write data

### 3. Multithreading Architecture

#### Thread Pool Pattern
```
Main Thread:
  ├─ Accept Connection 1 → Thread Pool
  ├─ Accept Connection 2 → Thread Pool
  ├─ Accept Connection 3 → Thread Pool
  └─ Continue listening...

Worker Threads:
  ├─ Thread 1: Handle Connection 1
  ├─ Thread 2: Handle Connection 2
  ├─ Thread 3: Handle Connection 3
  └─ Thread N: Handle Connection N
```

#### Key Concepts
- **Thread Pool/Executor Service** - Reuse threads instead of creating new ones
- **Synchronization** - Protect shared resources
- **Thread Safety** - Ensure data consistency
- **Graceful Shutdown** - Close all threads properly

### 4. Connection Management

#### Keep-Alive Connections
- Single TCP connection handles multiple requests
- Reduces overhead of creating new connections
- Client sends `Connection: keep-alive` header
- Server keeps connection open for next request

#### Connection Timeout
- Close idle connections after X seconds
- Prevent resource exhaustion
- Implement with SocketTimeout

### 5. Request Parsing

#### Parsing Steps
1. Read request line: `METHOD /path HTTP/1.1`
2. Parse headers: `Header-Name: value`
3. Read body if Content-Length > 0
4. Validate request format

#### Edge Cases
- Malformed headers
- Missing required headers
- Body larger than expected
- Invalid HTTP version

---

## Technology Stack

### Core Technologies

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| **Language** | Java | 11 LTS+ | Primary development language |
| **Build Tool** | Maven | 3.6+ | Build automation and dependency management |
| **Testing** | JUnit 5 | 5.9+ | Unit and integration testing |
| **Logging** | SLF4J + Logback | 1.7.36 | Application logging |
| **HTTP Client** | HttpURLConnection or OkHttp | Built-in or 4.10+ | For testing |
| **Benchmarking** | JMH | 1.35+ | Performance profiling |

### Development Tools

| Tool | Purpose |
|------|---------|
| **Git** | Version control |
| **IDE** | IntelliJ IDEA or Eclipse |
| **Postman/cURL** | API testing |
| **JProfiler/YourKit** | Performance profiling |
| **Apache Bench (ab)** | Load testing |

### Maven Dependencies

```xml
<!-- JUnit 5 -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-api</artifactId>
    <version>5.9.2</version>
    <scope>test</scope>
</dependency>

<!-- SLF4J + Logback -->
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-api</artifactId>
    <version>1.7.36</version>
</dependency>
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.4.5</version>
</dependency>

<!-- JSON Processing (for responses) -->
<dependency>
    <groupId>com.google.code.gson</groupId>
    <artifactId>gson</artifactId>
    <version>2.10.1</version>
</dependency>

<!-- JMH for Benchmarking -->
<dependency>
    <groupId>org.openjdk.jmh</groupId>
    <artifactId>jmh-core</artifactId>
    <version>1.35</version>
    <scope>test</scope>
</dependency>
```

---

## Project Requirements

### Functional Requirements

#### FR1: HTTP Protocol Support
- [x] Parse HTTP/1.1 requests correctly
- [x] Generate valid HTTP/1.1 responses
- [x] Support GET, POST, HEAD methods
- [x] Implement common HTTP status codes
- [x] Handle both requests with and without body

#### FR2: Request Handling
- [x] Route requests to appropriate handlers
- [x] Support static file serving
- [x] Support dynamic endpoint handling
- [x] Process query parameters
- [x] Process request headers

#### FR3: Response Generation
- [x] Generate correct response headers
- [x] Serve static content (HTML, CSS, JS, images)
- [x] Generate JSON responses
- [x] Handle file not found scenarios
- [x] Handle server errors gracefully

#### FR4: Concurrency
- [x] Accept multiple simultaneous connections
- [x] Handle each connection in separate thread
- [x] Support keep-alive connections
- [x] Manage thread pool efficiently
- [x] Gracefully shutdown all threads

#### FR5: Configuration
- [x] Configurable port
- [x] Configurable thread pool size
- [x] Configurable document root
- [x] Configurable timeout values
- [x] Configuration via properties file

### Non-Functional Requirements

#### NFR1: Performance
- [x] Handle 100+ concurrent connections
- [x] Respond to requests in < 100ms
- [x] Throughput of at least 1000 req/sec
- [x] Memory efficient thread management
- [x] Minimal CPU usage when idle

#### NFR2: Reliability
- [x] No memory leaks
- [x] Graceful error handling
- [x] Connection cleanup on errors
- [x] Timeout handling
- [x] No crashes on malformed requests

#### NFR3: Maintainability
- [x] Clean code architecture
- [x] Comprehensive documentation
- [x] Unit tests (>80% coverage)
- [x] Logging for debugging
- [x] Clear separation of concerns

#### NFR4: Usability
- [x] Easy to start server
- [x] Easy to configure
- [x] Clear error messages
- [x] Simple API for custom handlers
- [x] Example usage included

---

## Core Features

### MVP (Minimum Viable Product) - Week 1

#### Feature 1: Basic Server Socket
- Create ServerSocket listening on configurable port
- Accept incoming TCP connections
- Read raw bytes from socket

#### Feature 2: HTTP Request Parsing
- Parse request line (METHOD, PATH, VERSION)
- Parse request headers
- Validate HTTP format
- Handle malformed requests

#### Feature 3: HTTP Response Generation
- Build response line (VERSION, STATUS, MESSAGE)
- Build response headers
- Send response body
- Proper line endings (CRLF)

#### Feature 4: Static File Serving
- Serve files from document root directory
- Detect content type (HTML, CSS, JS, images)
- Handle file not found (404)
- Set appropriate Content-Length header

#### Feature 5: Basic Threading
- Use thread per connection model initially
- Accept connection, spawn thread
- Thread handles request/response
- Thread exits when done

#### Example Usage
```bash
# Start server on port 8080
java -jar http-server.jar --port 8080 --docroot ./public

# Make request
curl http://localhost:8080/index.html
curl http://localhost:8080/api/hello
```

### Phase 1 Enhancements - Week 2

#### Feature 6: Thread Pool
- Use ExecutorService instead of creating threads
- Configurable thread pool size
- Queue incoming requests
- Reuse threads efficiently

#### Feature 7: Keep-Alive Connections
- Keep TCP connection open after response
- Handle multiple requests on single connection
- Timeout idle connections
- Client can send `Connection: close` to close

#### Feature 8: Query Parameter Parsing
- Extract query string from URL
- Parse key=value pairs
- Handle URL encoding/decoding
- Make available to request handlers

#### Feature 9: POST Request Handling
- Read Content-Length header
- Read request body
- Parse form data or JSON
- Make available to handlers

#### Feature 10: Custom Request Handlers
- Register handlers for specific paths/patterns
- Handler receives parsed request object
- Handler generates response
- Example: `/api/users` -> UserHandler

#### Feature 11: Configuration System
- Load from config.properties file
- Override with command-line arguments
- Support default values
- Example config:
```properties
server.port=8080
server.thread-pool-size=50
server.connection-timeout=30
server.document-root=./public
server.keep-alive=true
```

#### Feature 12: Logging System
- Integrated SLF4J logging
- Log all requests and responses
- Log errors with stack traces
- Configurable log levels

### Phase 1 Advanced - Week 2-3

#### Feature 13: Performance Optimization
- Connection pooling
- Buffer reuse
- Minimal object allocation
- Socket timeout handling

#### Feature 14: Error Handling
- 400 Bad Request for malformed HTTP
- 404 Not Found for missing resources
- 405 Method Not Allowed
- 500 Internal Server Error for exceptions
- Error pages with meaningful messages

#### Feature 15: Response Compression (Optional)
- Gzip compression support
- Client requests via `Accept-Encoding: gzip`
- Server responds with `Content-Encoding: gzip`
- Reduces bandwidth usage

#### Feature 16: Benchmarking & Profiling
- JMH benchmarks for request parsing
- Load testing with Apache Bench
- Memory profiling
- CPU profiling
- Performance comparison document

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     HTTP Server Application                 │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ Main Thread  │  │ Request      │  │ Response         │  │
│  │              │  │ Parser       │  │ Builder          │  │
│  │ - Listen on  │  │              │  │                  │  │
│  │   port       │  │ - Parse HTTP │  │ - Build headers  │  │
│  │ - Accept     │  │   request    │  │ - Set status     │  │
│  │   connections│  │ - Extract    │  │ - Add body       │  │
│  │ - Submit to  │  │   headers    │  │ - Serialize      │  │
│  │   thread pool│  │ - Parse body │  │                  │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
│        │                  │                   │             │
│        └──────────────────┼───────────────────┘             │
│                           │                                  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │          Thread Pool (ExecutorService)              │    │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐ │    │
│  │  │ Worker 1 │ │ Worker 2 │ │ Worker 3 │ │Worker N│ │    │
│  │  └──────────┘ └──────────┘ └──────────┘ └────────┘ │    │
│  │                                                      │    │
│  │  Each worker:                                       │    │
│  │  - Handle socket I/O                                │    │
│  │  - Parse request                                    │    │
│  │  - Execute handler                                  │    │
│  │  - Build response                                   │    │
│  │  - Send response                                    │    │
│  └─────────────────────────────────────────────────────┘    │
│        │              │              │                       │
│        └──────────────┼──────────────┘                       │
│                       │                                      │
│  ┌────────────────────────────────────────────────────┐     │
│  │         Request Handler Mappings                   │     │
│  │  ┌─────────────────────────────────────────────┐   │     │
│  │  │ /index.html      -> StaticFileHandler       │   │     │
│  │  │ /api/hello       -> HelloApiHandler         │   │     │
│  │  │ /api/users       -> UserApiHandler          │   │     │
│  │  │ /*               -> DefaultStaticHandler    │   │     │
│  │  └─────────────────────────────────────────────┘   │     │
│  └────────────────────────────────────────────────────┘     │
│                                                              │
│  ┌──────────────────────────────────────────────────┐       │
│  │        Configuration & Resources                 │       │
│  │  - Properties file                               │       │
│  │  - Document root directory                       │       │
│  │  - Logging configuration                         │       │
│  │  - Thread pool settings                          │       │
│  └──────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────┘

                         ↓ ↓ ↓

         ┌────────────────────────────────┐
         │   Client Connections           │
         │                                │
         │  Socket 1 ← HTTP Request       │
         │  Socket 2 ← HTTP Request       │
         │  Socket 3 ← HTTP Request       │
         │  Socket N ← HTTP Request       │
         └────────────────────────────────┘
```

### Class Structure

```
com.httpserver
├── core/
│   ├── HttpServer.java
│   │   - Main server class
│   │   - Creates ServerSocket
│   │   - Manages thread pool
│   │   - Registers handlers
│   │
│   ├── HttpRequestParser.java
│   │   - Parses HTTP requests
│   │   - Extracts headers, body, query params
│   │   - Validates format
│   │
│   ├── HttpResponseBuilder.java
│   │   - Builds HTTP responses
│   │   - Sets headers, status, body
│   │   - Generates bytes
│   │
│   └── ClientHandler.java
│       - Runs in worker thread
│       - Reads request from socket
│       - Finds handler
│       - Executes handler
│       - Sends response
│
├── model/
│   ├── HttpRequest.java
│   │   - Represents HTTP request
│   │   - Method, path, headers, body
│   │   - Query parameters
│   │
│   ├── HttpResponse.java
│   │   - Represents HTTP response
│   │   - Status, headers, body
│   │
│   └── RequestHandler.java
│       - Interface for request handlers
│       - Process(HttpRequest) -> HttpResponse
│
├── handler/
│   ├── StaticFileHandler.java
│   │   - Serve static files
│   │   - Detect MIME types
│   │
│   ├── DefaultHandler.java
│   │   - Handle unmapped requests
│   │   - Return 404
│   │
│   └── ApiHandler.java (example)
│       - Handle API endpoints
│       - Custom business logic
│
├── util/
│   ├── ContentTypeDetector.java
│   │   - Detect MIME types
│   │
│   ├── UrlDecoder.java
│   │   - URL decode query params
│   │
│   ├── HeaderParser.java
│   │   - Parse HTTP headers
│   │
│   └── Configuration.java
│       - Load and manage config
│
└── Main.java
    - Entry point
    - Parse arguments
    - Create and start server
```

### Key Design Patterns

#### 1. Handler Pattern
```java
public interface RequestHandler {
    HttpResponse handle(HttpRequest request);
}

// Implementations
public class StaticFileHandler implements RequestHandler { ... }
public class ApiHandler implements RequestHandler { ... }
```

#### 2. Builder Pattern
```java
public class HttpResponseBuilder {
    private HttpResponse response;
    
    public HttpResponseBuilder setStatus(int status) { ... }
    public HttpResponseBuilder setHeader(String key, String value) { ... }
    public HttpResponseBuilder setBody(byte[] body) { ... }
    public HttpResponse build() { ... }
}
```

#### 3. Thread Pool Pattern
```java
ExecutorService threadPool = Executors.newFixedThreadPool(50);

while (serverRunning) {
    Socket clientSocket = serverSocket.accept();
    ClientHandler handler = new ClientHandler(clientSocket);
    threadPool.execute(handler);
}
```

#### 4. Factory Pattern
```java
public class HandlerFactory {
    public static RequestHandler getHandler(String path) {
        if (path.startsWith("/api")) {
            return new ApiHandler();
        } else if (path.endsWith(".html") || path.endsWith(".css")) {
            return new StaticFileHandler();
        }
        return new DefaultHandler();
    }
}
```

---

## Implementation Plan

### Phase 1: Setup & Basic Infrastructure (Days 1-2)

#### Step 1: Project Setup
```bash
# Create Maven project
mvn archetype:generate -DgroupId=com.httpserver \
    -DartifactId=http-server \
    -DarchetypeArtifactId=maven-archetype-quickstart

# Add dependencies to pom.xml
# Add logback configuration
# Add main class
```

#### Step 2: Configuration System
```java
// Configuration.java
public class Configuration {
    private int port;
    private int threadPoolSize;
    private String documentRoot;
    private int connectionTimeout;
    private boolean keepAlive;
    
    public static Configuration load() {
        // Load from properties file
        // Override with system properties
        // Set defaults
    }
}
```

#### Step 3: Basic Logger Setup
```java
// Log all actions
private static final Logger logger = LoggerFactory.getLogger(HttpServer.class);

logger.info("Server starting on port: {}", port);
logger.debug("Accepted connection from: {}", socket.getInetAddress());
logger.error("Error handling request", exception);
```

### Phase 2: HTTP Protocol Implementation (Days 2-4)

#### Step 4: HTTP Request Parser
```java
// HttpRequestParser.java
public class HttpRequestParser {
    public static HttpRequest parse(InputStream input) throws IOException {
        // Read request line: METHOD /path HTTP/1.1
        // Parse into method, path, version
        
        // Read headers until blank line
        // Parse each header into key-value
        
        // If POST/PUT, read body
        // Use Content-Length header
        
        // Return HttpRequest object
    }
}
```

**Implementation Details:**
- Read line-by-line from socket
- Split by spaces and colons
- Handle edge cases:
  - Extra spaces
  - Case sensitivity
  - Missing headers
  - Incomplete requests

#### Step 5: HTTP Response Builder
```java
// HttpResponseBuilder.java
public class HttpResponseBuilder {
    private int statusCode;
    private Map<String, String> headers;
    private byte[] body;
    
    public HttpResponseBuilder setStatus(int code) { ... }
    public HttpResponseBuilder addHeader(String key, String value) { ... }
    public HttpResponseBuilder setBody(byte[] content) { ... }
    
    public byte[] build() {
        // Build: "HTTP/1.1 {code} {message}\r\n"
        // Add headers: "key: value\r\n"
        // Add blank line: "\r\n"
        // Add body
        return serialized bytes
    }
}
```

#### Step 6: Model Classes
```java
// HttpRequest.java
public class HttpRequest {
    private String method;        // GET, POST, etc.
    private String path;          // /index.html
    private String version;       // HTTP/1.1
    private Map<String, String> headers;
    private byte[] body;
    private Map<String, String> queryParams;
    
    // Getters and utility methods
}

// HttpResponse.java
public class HttpResponse {
    private int statusCode;
    private String statusMessage;
    private Map<String, String> headers;
    private byte[] body;
    
    // Getters
}
```

### Phase 3: Socket & Threading (Days 4-6)

#### Step 7: Client Handler
```java
// ClientHandler.java - runs in thread pool
public class ClientHandler implements Runnable {
    private Socket socket;
    
    @Override
    public void run() {
        try {
            // 1. Read request from socket
            HttpRequest request = HttpRequestParser.parse(
                socket.getInputStream()
            );
            
            // 2. Find handler for request
            RequestHandler handler = handlerRegistry.get(request.getPath());
            
            // 3. Execute handler
            HttpResponse response = handler.handle(request);
            
            // 4. Send response
            socket.getOutputStream().write(response.getBytes());
            socket.getOutputStream().flush();
            
            // 5. Close socket or keep alive
            if (shouldClose(request)) {
                socket.close();
            }
        } catch (Exception e) {
            logger.error("Error handling client", e);
            // Send error response
        }
    }
    
    private boolean shouldClose(HttpRequest request) {
        String connection = request.getHeader("Connection");
        return "close".equalsIgnoreCase(connection);
    }
}
```

#### Step 8: Main Server Class
```java
// HttpServer.java
public class HttpServer {
    private ServerSocket serverSocket;
    private ExecutorService threadPool;
    private Map<String, RequestHandler> handlers;
    private boolean running;
    
    public void start() throws IOException {
        serverSocket = new ServerSocket(config.getPort());
        threadPool = Executors.newFixedThreadPool(
            config.getThreadPoolSize()
        );
        running = true;
        
        logger.info("Server started on port {}", config.getPort());
        
        while (running) {
            try {
                Socket clientSocket = serverSocket.accept();
                ClientHandler handler = new ClientHandler(
                    clientSocket,
                    handlers
                );
                threadPool.execute(handler);
            } catch (IOException e) {
                logger.error("Error accepting connection", e);
            }
        }
    }
    
    public void stop() {
        running = false;
        threadPool.shutdown();
        try {
            serverSocket.close();
        } catch (IOException e) {
            logger.error("Error closing server socket", e);
        }
    }
    
    public void registerHandler(String path, RequestHandler handler) {
        handlers.put(path, handler);
    }
}
```

### Phase 4: Static File Serving (Days 6-7)

#### Step 9: Static File Handler
```java
// StaticFileHandler.java
public class StaticFileHandler implements RequestHandler {
    private String documentRoot;
    
    @Override
    public HttpResponse handle(HttpRequest request) {
        String filePath = documentRoot + request.getPath();
        File file = new File(filePath);
        
        // Check if file exists
        if (!file.exists()) {
            return new HttpResponseBuilder()
                .setStatus(404)
                .setBody("404 Not Found".getBytes())
                .build();
        }
        
        // Check if it's a file (not directory)
        if (!file.isFile()) {
            return new HttpResponseBuilder()
                .setStatus(403)
                .setBody("403 Forbidden".getBytes())
                .build();
        }
        
        try {
            // Read file content
            byte[] content = Files.readAllBytes(file.toPath());
            
            // Detect MIME type
            String mimeType = ContentTypeDetector.detect(filePath);
            
            // Build response
            return new HttpResponseBuilder()
                .setStatus(200)
                .addHeader("Content-Type", mimeType)
                .addHeader("Content-Length", String.valueOf(content.length))
                .setBody(content)
                .build();
        } catch (IOException e) {
            logger.error("Error reading file", e);
            return new HttpResponseBuilder()
                .setStatus(500)
                .setBody("500 Internal Server Error".getBytes())
                .build();
        }
    }
}
```

#### Step 10: MIME Type Detection
```java
// ContentTypeDetector.java
public class ContentTypeDetector {
    private static final Map<String, String> MIME_TYPES = new HashMap<>();
    
    static {
        MIME_TYPES.put(".html", "text/html");
        MIME_TYPES.put(".css", "text/css");
        MIME_TYPES.put(".js", "application/javascript");
        MIME_TYPES.put(".json", "application/json");
        MIME_TYPES.put(".png", "image/png");
        MIME_TYPES.put(".jpg", "image/jpeg");
        MIME_TYPES.put(".gif", "image/gif");
        MIME_TYPES.put(".svg", "image/svg+xml");
        MIME_TYPES.put(".pdf", "application/pdf");
        MIME_TYPES.put(".txt", "text/plain");
    }
    
    public static String detect(String filePath) {
        int lastDot = filePath.lastIndexOf('.');
        if (lastDot == -1) {
            return "application/octet-stream";
        }
        
        String extension = filePath.substring(lastDot).toLowerCase();
        return MIME_TYPES.getOrDefault(extension, "application/octet-stream");
    }
}
```

### Phase 5: Testing & Refinement (Days 7-9)

#### Step 11: Unit Tests
```java
// HttpRequestParserTest.java
public class HttpRequestParserTest {
    
    @Test
    public void testParseSimpleGetRequest() throws IOException {
        String request = "GET /index.html HTTP/1.1\r\n" +
                        "Host: localhost\r\n" +
                        "Content-Length: 0\r\n\r\n";
        
        HttpRequest parsed = HttpRequestParser.parse(
            new ByteArrayInputStream(request.getBytes())
        );
        
        assertEquals("GET", parsed.getMethod());
        assertEquals("/index.html", parsed.getPath());
        assertEquals("HTTP/1.1", parsed.getVersion());
    }
    
    @Test
    public void testParsePostRequest() throws IOException {
        String request = "POST /api/users HTTP/1.1\r\n" +
                        "Host: localhost\r\n" +
                        "Content-Type: application/json\r\n" +
                        "Content-Length: 13\r\n\r\n" +
                        "{\"name\":\"John\"}";
        
        HttpRequest parsed = HttpRequestParser.parse(
            new ByteArrayInputStream(request.getBytes())
        );
        
        assertEquals("POST", parsed.getMethod());
        assertEquals("/api/users", parsed.getPath());
        assertNotNull(parsed.getBody());
    }
}

// HttpResponseBuilderTest.java
public class HttpResponseBuilderTest {
    
    @Test
    public void testBuildBasicResponse() {
        byte[] response = new HttpResponseBuilder()
            .setStatus(200)
            .addHeader("Content-Type", "text/html")
            .setBody("Hello World".getBytes())
            .build();
        
        String responseStr = new String(response);
        assertTrue(responseStr.contains("HTTP/1.1 200 OK"));
        assertTrue(responseStr.contains("Content-Type: text/html"));
        assertTrue(responseStr.contains("Hello World"));
    }
}

// ClientHandlerTest.java
@Test
public void testHandleSimpleRequest() throws IOException {
    // Mock socket
    ByteArrayInputStream input = new ByteArrayInputStream(
        "GET /index.html HTTP/1.1\r\n\r\n".getBytes()
    );
    ByteArrayOutputStream output = new ByteArrayOutputStream();
    
    // Create mock socket
    Socket socket = mock(Socket.class);
    when(socket.getInputStream()).thenReturn(input);
    when(socket.getOutputStream()).thenReturn(output);
    
    // Handle
    ClientHandler handler = new ClientHandler(socket, handlers);
    handler.run();
    
    // Verify response
    String response = output.toString();
    assertTrue(response.contains("HTTP/1.1"));
}
```

#### Step 12: Integration Tests
```java
// ServerIntegrationTest.java
public class ServerIntegrationTest {
    private HttpServer server;
    
    @Before
    public void setup() throws IOException {
        server = new HttpServer(8765);
        server.start();
    }
    
    @Test
    public void testGetRequest() throws Exception {
        URL url = new URL("http://localhost:8765/index.html");
        HttpURLConnection conn = (HttpURLConnection) url.openConnection();
        conn.setRequestMethod("GET");
        
        assertEquals(200, conn.getResponseCode());
        assertNotNull(conn.getHeaderField("Content-Type"));
    }
    
    @Test
    public void testPost Request() throws Exception {
        URL url = new URL("http://localhost:8765/api/echo");
        HttpURLConnection conn = (HttpURLConnection) url.openConnection();
        conn.setRequestMethod("POST");
        conn.setRequestProperty("Content-Type", "application/json");
        
        String body = "{\"message\":\"hello\"}";
        conn.setDoOutput(true);
        conn.getOutputStream().write(body.getBytes());
        
        assertEquals(200, conn.getResponseCode());
    }
    
    @After
    public void cleanup() {
        server.stop();
    }
}
```

### Phase 6: Performance & Optimization (Days 9-10)

#### Step 13: Load Testing
```bash
# Using Apache Bench
ab -n 10000 -c 100 http://localhost:8080/
# -n: total requests
# -c: concurrent connections

# Using wrk (more advanced)
wrk -t12 -c400 -d30s http://localhost:8080/
```

#### Step 14: Performance Profiling
```java
// JMH Benchmark
@Fork(value = 1)
@Warmup(iterations = 3)
@Measurement(iterations = 5)
public class RequestParserBenchmark {
    
    @Benchmark
    public HttpRequest parseSimpleRequest(Blackhole bh) throws IOException {
        String request = "GET / HTTP/1.1\r\nHost: localhost\r\n\r\n";
        return HttpRequestParser.parse(
            new ByteArrayInputStream(request.getBytes())
        );
    }
}

// Run: mvn jmh:benchmark
```

---

## Development Phases

### Week 1: Foundation & MVP

| Day | Tasks | Deliverable |
|-----|-------|------------|
| **1** | Project setup, dependencies, configuration | Runnable Maven project |
| **2** | HTTP request parser, response builder | Parse/build HTTP messages |
| **3** | Basic server socket, single-threaded | Accept 1 connection |
| **4** | Static file handler, MIME detection | Serve HTML/CSS/JS files |
| **5** | Thread pool implementation | Handle multiple connections |
| **6** | Error handling, 404/500 responses | Graceful error management |
| **7** | Testing framework, unit tests | >80% code coverage |

**Week 1 Demo:**
```bash
# Start server
java -jar http-server.jar --port 8080 --docroot ./public

# Test
curl http://localhost:8080/index.html
curl http://localhost:8080/style.css
curl http://localhost:8080/missing.html  # 404
```

### Week 2-3: Enhancement & Optimization

| Day | Tasks | Deliverable |
|-----|-------|------------|
| **8** | Keep-alive connections | Reuse TCP connections |
| **9** | Query parameter parsing | Support ?key=value |
| **10** | POST request handling | Read and parse body |
| **11** | Custom handler registration API | Plugin custom handlers |
| **12** | Configuration system | Load from properties |
| **13** | Logging system | Debug/info/error logs |
| **14** | Load testing & profiling | Benchmark report |
| **15** | Performance optimization | 1000+ req/sec |

**Week 2-3 Demo:**
```bash
# Multiple requests on same connection
curl -v http://localhost:8080/
curl -H "Connection: keep-alive" http://localhost:8080/

# Query parameters
curl "http://localhost:8080/api?name=John&age=30"

# POST data
curl -X POST -d "name=John" http://localhost:8080/api/users

# Load test
ab -n 10000 -c 100 http://localhost:8080/
```

---

## Testing Strategy

### Unit Testing Approach

#### 1. Parser Tests
```java
public class HttpRequestParserTests {
    
    @Test
    public void shouldParseSimpleGetRequest() { ... }
    
    @Test
    public void shouldParseWithQueryParameters() { ... }
    
    @Test
    public void shouldParsePostWithBody() { ... }
    
    @Test
    public void shouldThrowExceptionForMalformedRequest() { ... }
    
    @Test
    public void shouldHandleHeadersWithDifferentCases() { ... }
    
    @Test
    public void shouldParseKeepAliveHeader() { ... }
}
```

#### 2. Response Builder Tests
```java
public class HttpResponseBuilderTests {
    
    @Test
    public void shouldBuildValidHttpResponse() { ... }
    
    @Test
    public void shouldSetCorrectStatusLine() { ... }
    
    @Test
    public void shouldIncludeAllHeaders() { ... }
    
    @Test
    public void shouldAppendBodyCorrectly() { ... }
    
    @Test
    public void shouldHandleNullBody() { ... }
}
```

#### 3. Handler Tests
```java
public class StaticFileHandlerTests {
    
    @Test
    public void shouldServeExistingFile() { ... }
    
    @Test
    public void shouldReturn404ForMissingFile() { ... }
    
    @Test
    public void shouldSetCorrectMimeType() { ... }
    
    @Test
    public void shouldNotServeDirectories() { ... }
}
```

### Integration Testing Approach

```java
@ExtendWith(ServerExtension.class)
public class ServerIntegrationTests {
    
    private static final String BASE_URL = "http://localhost:8765";
    
    @Test
    public void shouldRespondToGetRequest() throws Exception {
        // Use HttpURLConnection or HttpClient
        // Make actual HTTP request
        // Verify response status and content
    }
    
    @Test
    public void shouldHandleMultipleSequentialRequests() throws Exception {
        // Make multiple requests
        // Verify each one succeeds
    }
    
    @Test
    public void shouldHandleConcurrentRequests() throws Exception {
        // Create thread pool
        // Submit multiple requests concurrently
        // Verify all complete successfully
    }
}
```

### Performance Testing

```java
// Load test with concurrent clients
public class LoadTest {
    
    @Test
    public void shouldHandle100ConcurrentConnections() throws Exception {
        ExecutorService executor = Executors.newFixedThreadPool(100);
        
        for (int i = 0; i < 100; i++) {
            executor.submit(() -> {
                // Make HTTP request
                // Record response time
                // Verify success
            });
        }
        
        executor.shutdown();
        executor.awaitTermination(1, TimeUnit.MINUTES);
        
        // Assert all succeeded
        // Assert average response time < 100ms
    }
}
```

### Test Coverage Goals
- **Minimum 80% code coverage**
- **100% coverage for critical paths** (parsing, response building)
- **Happy path and error paths** tested
- **Edge cases covered** (malformed data, timeouts, etc.)

---

## Performance Optimization

### 1. Buffer Reuse

```java
// Create buffers once, reuse them
private static final int BUFFER_SIZE = 8192;
private static final ThreadLocal<byte[]> buffer = 
    ThreadLocal.withInitial(() -> new byte[BUFFER_SIZE]);

// In handler
byte[] buf = buffer.get();
int bytesRead = input.read(buf);
```

### 2. Connection Pooling

```java
// Reuse socket connections
ServerSocket serverSocket = new ServerSocket(port);
Socket clientSocket = null;

while (!shouldClose) {
    if (clientSocket == null || clientSocket.isClosed()) {
        clientSocket = serverSocket.accept();
    }
    // Process request
}
```

### 3. String Interning for Headers

```java
// Headers are repeated, intern strings
private static final Map<String, String> headerCache = new HashMap<>();

String headerValue = headerCache.computeIfAbsent(
    raw,
    k -> k.intern()
);
```

### 4. Direct Memory Operations

```java
// Use byte arrays instead of String manipulation
private byte[] buildResponseLine(int statusCode) {
    return String.format("HTTP/1.1 %d OK\r\n", statusCode)
                 .getBytes(StandardCharsets.US_ASCII);
}
```

### 5. Thread Pool Sizing

```java
// Optimal thread pool size
int optimalSize = Runtime.getRuntime().availableProcessors() * 2;
ExecutorService pool = Executors.newFixedThreadPool(optimalSize);
```

### 6. I/O Optimization

```java
// Use buffered I/O
BufferedInputStream input = new BufferedInputStream(
    socket.getInputStream(),
    8192
);
BufferedOutputStream output = new BufferedOutputStream(
    socket.getOutputStream(),
    8192
);

// Batch writes
output.flush();
```

### 7. Memory Profiling

```bash
# Run with profiler
java -Xmx512m -XX:+PrintGCDetails \
     -XX:+PrintGCTimeStamps \
     -jar http-server.jar

# Monitor with jvisualvm
jvisualvm &
```

### Performance Targets

| Metric | Target |
|--------|--------|
| **Response Time (p50)** | < 50ms |
| **Response Time (p99)** | < 200ms |
| **Throughput** | 1000+ req/sec |
| **Concurrent Connections** | 100+ |
| **Memory Usage** | < 100MB for 50 connections |
| **CPU Usage** | < 50% for 1000 req/sec |

---

## Learning Resources

### Books

1. **"HTTP: The Definitive Guide"** by David Gourley
   - Comprehensive HTTP protocol reference
   - Best for deep understanding
   - Read: Chapters 1-6, 15-17

2. **"Java Concurrency in Practice"** by Brian Goetz
   - Threading and synchronization
   - Best for multithreading concepts
   - Read: Chapters 1-8, 12-14

3. **"Effective Java"** by Joshua Bloch
   - Best practices and patterns
   - Resource management
   - Read: Items 1-11, 60-68

### Online Resources

1. **MDN Web Docs - HTTP**
   - https://developer.mozilla.org/en-US/docs/Web/HTTP
   - Protocol specifications and examples

2. **Java Documentation**
   - https://docs.oracle.com/javase/tutorial/networking/
   - Official socket programming guide
   - Executor framework documentation

3. **HTTP/1.1 Specification**
   - https://tools.ietf.org/html/rfc7230
   - Official RFC for HTTP protocol

4. **Baeldung Tutorials**
   - https://www.baeldung.com/
   - Java networking tutorials
   - Concurrency tutorials

### Video Tutorials

1. **Java Socket Programming** (YouTube)
   - Search: "Java socket programming tutorial"
   - 30-minute introduction

2. **HTTP Protocol Explained** (YouTube)
   - Search: "HTTP protocol explained"
   - 20-minute overview

3. **Java Thread Pool** (YouTube)
   - Search: "Java ExecutorService tutorial"
   - Practical examples

### Practice Problems

1. **Build a simple echo server**
   - Accept connection, read line, write back, close

2. **Implement request/response classes**
   - Parse HTTP manually
   - Build valid responses

3. **Add multi-threading to echo server**
   - Handle multiple connections

4. **Serve files from directory**
   - List and serve files

---

## Code Structure

### Project Layout
```
MultiThreadHTTPServer/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/httpserver/
│   │   │       ├── core/
│   │   │       │   ├── HttpServer.java
│   │   │       │   ├── HttpRequestParser.java
│   │   │       │   ├── HttpResponseBuilder.java
│   │   │       │   └── ClientHandler.java
│   │   │       ├── model/
│   │   │       │   ├── HttpRequest.java
│   │   │       │   ├── HttpResponse.java
│   │   │       │   └── RequestHandler.java
│   │   │       ├── handler/
│   │   │       │   ├── StaticFileHandler.java
│   │   │       │   ├── DefaultHandler.java
│   │   │       │   └── ApiHandler.java
│   │   │       ├── util/
│   │   │       │   ├── Configuration.java
│   │   │       │   ├── ContentTypeDetector.java
│   │   │       │   ├── HeaderParser.java
│   │   │       │   └── UrlDecoder.java
│   │   │       └── Main.java
│   │   └── resources/
│   │       ├── logback.xml
│   │       └── config.properties
│   └── test/
│       ├── java/
│       │   └── com/httpserver/
│       │       ├── HttpRequestParserTest.java
│       │       ├── HttpResponseBuilderTest.java
│       │       ├── ClientHandlerTest.java
│       │       ├── ServerIntegrationTest.java
│       │       └── LoadTestBenchmark.java
│       └── resources/
│           ├── test-files/
│           │   ├── index.html
│           │   ├── style.css
│           │   └── script.js
│           └── logback-test.xml
├── public/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── pom.xml
├── README.md
├── config.properties
├── ARCHITECTURE.md
└── PERFORMANCE_REPORT.md
```

### pom.xml Configuration

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.httpserver</groupId>
    <artifactId>http-server</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <name>Multi-Threaded HTTP Server</name>
    <description>HTTP/1.1 server implementation in Java</description>

    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <!-- SLF4J API -->
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
            <version>1.7.36</version>
        </dependency>

        <!-- Logback -->
        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-classic</artifactId>
            <version>1.4.5</version>
        </dependency>

        <!-- JUnit 5 -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-api</artifactId>
            <version>5.9.2</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-engine</artifactId>
            <version>5.9.2</version>
            <scope>test</scope>
        </dependency>

        <!-- Mockito for testing -->
        <dependency>
            <groupId>org.mockito</groupId>
            <artifactId>mockito-core</artifactId>
            <version>5.2.0</version>
            <scope>test</scope>
        </dependency>

        <!-- JMH for benchmarking -->
        <dependency>
            <groupId>org.openjdk.jmh</groupId>
            <artifactId>jmh-core</artifactId>
            <version>1.35</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.10.1</version>
                <configuration>
                    <source>11</source>
                    <target>11</target>
                </configuration>
            </plugin>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>2.22.2</version>
            </plugin>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>3.4.1</version>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                        <configuration>
                            <transformers>
                                <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                    <mainClass>com.httpserver.Main</mainClass>
                                </transformer>
                            </transformers>
                        </configuration>
                    </execution>
                </executions>
            </plugin>

            <plugin>
                <groupId>org.jacoco</groupId>
                <artifactId>jacoco-maven-plugin</artifactId>
                <version>0.8.8</version>
                <executions>
                    <execution>
                        <goals>
                            <goal>prepare-agent</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>report</id>
                        <phase>test</phase>
                        <goals>
                            <goal>report</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

### Logback Configuration

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <!-- Console appender -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>
                %d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n
            </pattern>
        </encoder>
    </appender>

    <!-- File appender -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/http-server.log</file>
        <encoder>
            <pattern>
                %d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n
            </pattern>
        </encoder>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>logs/http-server-%d{yyyy-MM-dd}.%i.log</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>10</maxHistory>
        </rollingPolicy>
    </appender>

    <!-- Root logger -->
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="FILE"/>
    </root>

    <!-- Specific loggers -->
    <logger name="com.httpserver" level="DEBUG"/>

</configuration>
```

### config.properties

```properties
# Server Configuration
server.port=8080
server.thread-pool-size=50
server.connection-timeout=30
server.document-root=./public
server.keep-alive=true
server.keep-alive-timeout=5

# Performance Settings
server.buffer-size=8192
server.max-request-size=10485760

# Logging
logging.level=INFO
```

---

## Deployment & Demo

### Building the Project

```bash
# Build JAR
mvn clean package

# Run tests
mvn clean test

# Generate coverage report
mvn test jacoco:report
# View: target/site/jacoco/index.html
```

### Running the Server

```bash
# With default settings
java -jar target/http-server-1.0.0.jar

# With custom port
java -jar target/http-server-1.0.0.jar --port 9090

# With document root
java -jar target/http-server-1.0.0.jar --docroot /var/www/html

# With all options
java -jar target/http-server-1.0.0.jar \
    --port 8080 \
    --docroot ./public \
    --threads 100 \
    --timeout 60

# With JVM tuning
java -Xmx1024m -Xms512m \
     -XX:+UseG1GC \
     -jar target/http-server-1.0.0.jar
```

### Testing the Server

#### 1. Basic GET Request
```bash
curl -v http://localhost:8080/index.html
```

#### 2. Multiple Requests (Keep-Alive)
```bash
curl -v -H "Connection: keep-alive" http://localhost:8080/
curl http://localhost:8080/style.css
curl http://localhost:8080/script.js
```

#### 3. Query Parameters
```bash
curl "http://localhost:8080/api?name=John&age=30"
```

#### 4. POST Request
```bash
curl -X POST \
     -H "Content-Type: application/json" \
     -d '{"name":"John","age":30}' \
     http://localhost:8080/api/users
```

#### 5. HEAD Request
```bash
curl -I http://localhost:8080/index.html
```

#### 6. Error Cases
```bash
# 404 Not Found
curl http://localhost:8080/missing.html

# 405 Method Not Allowed
curl -X DELETE http://localhost:8080/index.html
```

### Load Testing

#### Using Apache Bench
```bash
# Install: apt-get install apache2-utils

# Simple test
ab -n 1000 -c 10 http://localhost:8080/

# Detailed test
ab -n 10000 -c 100 -t 60 http://localhost:8080/

# Output analysis
ab -n 10000 -c 100 http://localhost:8080/ | grep -E "Requests/sec|Time per request|Failed requests"
```

#### Using wrk (Alternative)
```bash
# Install: sudo apt-get install wrk

# Test
wrk -t12 -c400 -d30s http://localhost:8080/

# With custom script
wrk -t12 -c400 -d30s -s script.lua http://localhost:8080/
```

#### Using Apache JMeter
```bash
# Create test plan
# - Thread Group: 100 threads, 10 second ramp-up
# - HTTP Sampler: GET /
# - View Results Tree
# - Aggregate Report

jmeter -n -t test_plan.jmx -l results.jtl -j jmeter.log
```

### Performance Demo

Create a performance report:

```
PERFORMANCE REPORT
==================

Hardware:
- CPU: Intel Core i7-9700K
- RAM: 16GB
- OS: Ubuntu 20.04

Test Configuration:
- Concurrent connections: 100
- Total requests: 10,000
- Duration: 30 seconds

Results:
--------
Requests/sec:      1,245
Average response:  80.4ms
Min response:      2.1ms
Max response:      245.3ms
95th percentile:   150ms
99th percentile:   225ms

Memory Usage:
- Startup: 45MB
- Under load: 125MB
- Peak: 145MB

CPU Usage:
- Idle: <1%
- Under load: 45%

Conclusion:
The server successfully handles 1,245 requests per second
with an average response time of 80ms, demonstrating
good performance for a custom implementation.
```

---

## Troubleshooting

### Common Issues & Solutions

#### Issue 1: "Address already in use"
```
Error: java.net.BindException: Address already in use

Solution:
# Find process using port
lsof -i :8080

# Kill process
kill -9 <PID>

# Or use different port
java -jar http-server.jar --port 9090
```

#### Issue 2: "Connection refused"
```
Error: java.net.ConnectException: Connection refused

Solution:
# Check if server is running
netstat -tuln | grep 8080

# Start server
java -jar http-server.jar

# Check firewall
sudo ufw allow 8080
```

#### Issue 3: "Out of memory"
```
Error: java.lang.OutOfMemoryError: Java heap space

Solution:
# Increase heap size
java -Xmx1024m -jar http-server.jar

# Monitor memory
jstat -gc -h10 <PID> 1000
```

#### Issue 4: "Slow response times"
```
Cause: Thread pool too small or poorly sized

Solution:
# Monitor threads
jstack <PID> | grep "prio=" | wc -l

# Increase thread pool
java -jar http-server.jar --threads 200

# Use G1GC
java -XX:+UseG1GC -jar http-server.jar
```

#### Issue 5: "Connection timeout"
```
Error: Request times out after 30 seconds

Solution:
# Increase timeout
java -jar http-server.jar --timeout 60

# Check if server is under load
# Consider increasing thread pool size
```

#### Issue 6: "Files not found"
```
Error: 404 Not Found for existing files

Solution:
# Verify document root
java -jar http-server.jar --docroot /var/www/html

# Check file permissions
ls -la /var/www/html/

# Verify path is absolute
```

#### Issue 7: "POST data not being read"
```
Issue: Request body is empty or truncated

Solution:
# Verify Content-Length header
# Ensure body is sent before Content-Length

# In curl:
curl -X POST -H "Content-Length: 13" -d '{"key":"val"}' http://localhost:8080/
```

#### Issue 8: "Keep-alive not working"
```
Issue: New connection for each request

Solution:
# Verify server supports keep-alive
# Enable in config
server.keep-alive=true

# Client must send Connection: keep-alive
curl -H "Connection: keep-alive" http://localhost:8080/
```

### Debug Tips

#### Enable Debug Logging
```properties
# In logback.xml
<logger name="com.httpserver" level="DEBUG"/>
```

#### Print Request Details
```java
logger.debug("Request: {} {}", request.getMethod(), request.getPath());
logger.debug("Headers: {}", request.getHeaders());
logger.debug("Body: {}", new String(request.getBody()));
```

#### Monitor Threads
```bash
# In terminal
jps -l                    # List Java processes
jstack <PID>             # Thread dump
jconsole <PID>           # GUI monitoring
```

#### Monitor Connections
```bash
# Linux/Mac
netstat -an | grep 8080
lsof -i :8080

# Windows
netstat -ano | findstr :8080
```

---

## Next Steps After Phase 1

Once you've completed this HTTP server project, you'll be ready for:

1. **Phase 2: In-Memory Key-Value Store**
   - Use HTTP server as interface
   - Implement caching with TTL
   - Add persistence layer

2. **Phase 3: Raft Consensus**
   - Replicate data across multiple servers
   - Leader election
   - Fault tolerance

3. **Final Project: Distributed Database**
   - Combine all three phases
   - Custom protocol for node communication
   - Full replication and consistency

---

## Summary

This comprehensive document provides everything you need to build a production-quality HTTP server in Java from scratch. By the end, you'll understand:

✅ HTTP/1.1 protocol at the wire level  
✅ TCP socket programming in Java  
✅ Multithreading and thread pools  
✅ Request/response parsing  
✅ Performance optimization  
✅ Testing and profiling  

Good luck with your project! 🚀
