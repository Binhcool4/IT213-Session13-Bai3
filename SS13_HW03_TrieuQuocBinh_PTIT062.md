# Giải Quyết Bài Toán: Triển Khai Custom Java Tool & Tích Hợp Multi-Server Vào `ChatClient`

Ứng dụng RikkeiExpress hiện có:

```text
PostgreSQL MCP Server
        |
        +---- Database Tools
        |
        v
Spring Boot MCP Client
        ^
        |
FileSystem MCP Server
        |
        +---- File Tools

Spring Boot Client
        |
        +---- archiveOldLogsTool
```

Mục tiêu của bài là gom toàn bộ các Tool thành một registry duy nhất:

```text
                 Spring Boot Application
                          |
                          v
                 McpToolRegistryConfig
                          |
             +------------+-------------+
             |            |             |
             v            v             v
       PostgreSQL      FileSystem    Custom Tool
          MCP             MCP       archiveOldLogs
             |              |             |
             +--------------+-------------+
                            |
                            v
                       ChatClient
                            |
                            v
                         AI Agent
```

---

# 1. DTO: `ArchiveRequest.java`

`ArchiveRequest` chứa thông tin mà AI Agent truyền vào Custom Tool.

```java
package vn.rikkeiexpress.dto;

public record ArchiveRequest(
        String logDirectoryPath,
        String archiveZipName
) {
}
```

Ví dụ Agent có thể tạo request:

```text
logDirectoryPath = C:/data/logistics/logs/
archiveZipName   = logistics-logs-2026-08-27.zip
```

---

# 2. DTO: `ArchiveResponse.java`

Kết quả trả về cho AI Agent:

```java
package vn.rikkeiexpress.dto;

public record ArchiveResponse(
        String archiveFilePath,
        int filesArchivedCount,
        long freedSpaceBytes,
        String status
) {
}
```

Ví dụ:

```text
archiveFilePath:
C:/data/logistics/archives/logistics-logs-2026-08-27.zip

filesArchivedCount:
5

freedSpaceBytes:
245760

status:
SUCCESS
```

---

# 3. Custom Tool: `ArchiveOldLogsTool.java`

Đây là phần chính của bài.

Tool thực hiện:

1. Kiểm tra thư mục log.
2. Kiểm tra tên file ZIP.
3. Tìm các file `.log`.
4. Tính tổng dung lượng.
5. Nén bằng `ZipOutputStream`.
6. Kiểm tra ZIP được tạo thành công.
7. Xóa các file `.log` đã được nén.
8. Trả về `ArchiveResponse`.
9. Ghi log bằng SLF4J.

```java
package vn.rikkeiexpress.tool;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import vn.rikkeiexpress.dto.ArchiveRequest;
import vn.rikkeiexpress.dto.ArchiveResponse;

import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;
import java.util.ArrayList;
import java.util.List;
import java.util.function.Function;
import java.util.zip.ZipEntry;
import java.util.zip.ZipOutputStream;

@Configuration
public class ArchiveOldLogsTool {

    private static final Logger log =
            LoggerFactory.getLogger(ArchiveOldLogsTool.class);

    private static final Path BASE_DIR =
            Path.of("C:/data/logistics")
                    .toAbsolutePath()
                    .normalize();

    private static final Path ARCHIVE_DIR =
            BASE_DIR.resolve("archives")
                    .normalize();

    /**
     * Custom Java Tool:
     * archiveOldLogsTool
     */
    @Bean(name = "archiveOldLogsTool")
    public Function<ArchiveRequest, ArchiveResponse>
    archiveOldLogsTool() {

        return request -> {

            log.info(
                    "archiveOldLogsTool started. directory={}, zip={}",
                    request.logDirectoryPath(),
                    request.archiveZipName()
            );

            try {

                /*
                 * =================================================
                 * 1. Validate input
                 * =================================================
                 */

                if (request == null) {
                    throw new IllegalArgumentException(
                            "Archive request cannot be null."
                    );
                }

                if (request.logDirectoryPath() == null
                        || request.logDirectoryPath().isBlank()) {

                    throw new IllegalArgumentException(
                            "Log directory path cannot be empty."
                    );
                }

                if (request.archiveZipName() == null
                        || request.archiveZipName().isBlank()) {

                    throw new IllegalArgumentException(
                            "Archive ZIP name cannot be empty."
                    );
                }


                /*
                 * =================================================
                 * 2. Validate log directory
                 * =================================================
                 */

                Path logDirectory = Path.of(
                                request.logDirectoryPath()
                        )
                        .toAbsolutePath()
                        .normalize();

                /*
                 * Chỉ cho phép thao tác bên trong:
                 *
                 * C:/data/logistics/
                 */
                if (!logDirectory.startsWith(BASE_DIR)) {

                    throw new SecurityException(
                            "Log directory is outside allowed base directory."
                    );
                }

                if (!Files.exists(logDirectory)) {

                    throw new IOException(
                            "Log directory does not exist: "
                                    + logDirectory
                    );
                }

                if (!Files.isDirectory(logDirectory)) {

                    throw new IOException(
                            "Log path is not a directory: "
                                    + logDirectory
                    );
                }


                /*
                 * =================================================
                 * 3. Validate ZIP name
                 * =================================================
                 */

                String zipName =
                        request.archiveZipName().trim();

                /*
                 * Không cho phép:
                 *
                 * ../file.zip
                 * C:/something/file.zip
                 * subdir/file.zip
                 */
                Path zipPath = ARCHIVE_DIR
                        .resolve(zipName)
                        .normalize();

                if (!zipPath.startsWith(ARCHIVE_DIR)) {

                    throw new SecurityException(
                            "Invalid archive path."
                    );
                }

                if (!zipName.toLowerCase()
                        .endsWith(".zip")) {

                    throw new IllegalArgumentException(
                            "Archive file must have .zip extension."
                    );
                }


                /*
                 * =================================================
                 * 4. Create archive directory
                 * =================================================
                 */

                Files.createDirectories(
                        ARCHIVE_DIR
                );


                /*
                 * =================================================
                 * 5. Find .log files
                 * =================================================
                 */

                List<Path> logFiles =
                        new ArrayList<>();

                try (var stream =
                             Files.list(logDirectory)) {

                    stream.filter(Files::isRegularFile)
                            .filter(path ->
                                    path.getFileName()
                                            .toString()
                                            .toLowerCase()
                                            .endsWith(".log"))
                            .forEach(logFiles::add);
                }


                /*
                 * Không có log để archive.
                 */
                if (logFiles.isEmpty()) {

                    log.info(
                            "No .log files found in {}",
                            logDirectory
                    );

                    return new ArchiveResponse(
                            zipPath.toString(),
                            0,
                            0,
                            "NO_LOG_FILES"
                    );
                }


                /*
                 * =================================================
                 * 6. Calculate total size
                 * =================================================
                 */

                long totalBytes = 0;

                for (Path logFile : logFiles) {

                    totalBytes += Files.size(logFile);
                }


                /*
                 * =================================================
                 * 7. Create ZIP
                 * =================================================
                 */

                log.info(
                        "Creating archive: {}",
                        zipPath
                );

                try (
                        OutputStream outputStream =
                                Files.newOutputStream(
                                        zipPath,
                                        StandardOpenOption.CREATE,
                                        StandardOpenOption.TRUNCATE_EXISTING
                                );

                        ZipOutputStream zipOutputStream =
                                new ZipOutputStream(
                                        outputStream
                                )
                ) {

                    byte[] buffer =
                            new byte[8192];

                    for (Path logFile : logFiles) {

                        ZipEntry entry =
                                new ZipEntry(
                                        logFile.getFileName()
                                                .toString()
                                );

                        zipOutputStream.putNextEntry(
                                entry
                        );

                        try (InputStream inputStream =
                                     Files.newInputStream(
                                             logFile
                                     )) {

                            int bytesRead;

                            while ((bytesRead =
                                    inputStream.read(buffer)) != -1) {

                                zipOutputStream.write(
                                        buffer,
                                        0,
                                        bytesRead
                                );
                            }
                        }

                        zipOutputStream.closeEntry();
                    }
                }


                /*
                 * =================================================
                 * 8. Verify ZIP
                 * =================================================
                 */

                if (!Files.exists(zipPath)
                        || Files.size(zipPath) == 0) {

                    throw new IOException(
                            "Archive ZIP was not created successfully."
                    );
                }


                /*
                 * =================================================
                 * 9. Delete original logs
                 * =================================================
                 */

                int deletedCount = 0;

                for (Path logFile : logFiles) {

                    try {

                        Files.deleteIfExists(logFile);

                        deletedCount++;

                        log.info(
                                "Deleted archived log: {}",
                                logFile
                        );

                    } catch (IOException e) {

                        log.error(
                                "Failed to delete log file: {}",
                                logFile,
                                e
                        );
                    }
                }


                /*
                 * =================================================
                 * 10. Return response
                 * =================================================
                 */

                log.info(
                        "archiveOldLogsTool completed. " +
                                "files={}, freedBytes={}, archive={}",
                        deletedCount,
                        totalBytes,
                        zipPath
                );

                return new ArchiveResponse(
                        zipPath.toString(),
                        deletedCount,
                        totalBytes,
                        "SUCCESS"
                );

            } catch (SecurityException e) {

                log.error(
                        "Security violation in archiveOldLogsTool: {}",
                        e.getMessage()
                );

                return new ArchiveResponse(
                        null,
                        0,
                        0,
                        "SECURITY_ERROR"
                );

            } catch (IOException e) {

                log.error(
                        "I/O error in archiveOldLogsTool",
                        e
                );

                return new ArchiveResponse(
                        null,
                        0,
                        0,
                        "IO_ERROR"
                );

            } catch (Exception e) {

                log.error(
                        "Unexpected error in archiveOldLogsTool",
                        e
                );

                return new ArchiveResponse(
                        null,
                        0,
                        0,
                        "ERROR"
                );
            }
        };
    }
}
```

---

# 4. Cách Custom Tool hoạt động

Giả sử thư mục:

```text
C:/data/logistics/logs/
```

có:

```text
delivery-001.log
delivery-002.log
payment-001.log
sorting-001.log
error-001.log
```

Agent gọi:

```text
archiveOldLogsTool
```

với:

```text
logDirectoryPath:
C:/data/logistics/logs/

archiveZipName:
logistics-logs-2026-08-27.zip
```

Tool sẽ tạo:

```text
C:/data/logistics/
│
├── logs/
│   ├── delivery-001.log
│   ├── delivery-002.log
│   ├── ...
│
└── archives/
    └── logistics-logs-2026-08-27.zip
```

Sau khi thành công:

```text
C:/data/logistics/
│
├── logs/
│   └── (empty)
│
└── archives/
    └── logistics-logs-2026-08-27.zip
```

---

# 5. Cấu hình `McpToolRegistryConfig.java`

Bây giờ chúng ta gom:

```text
postgresMcpClient
filesystemMcpClient
archiveOldLogsTool
```

vào `ChatClient`.

```java
package vn.rikkeiexpress.config;

import io.modelcontextprotocol.client.McpSyncClient;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.model.function.FunctionCallback;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import vn.rikkeiexpress.dto.ArchiveRequest;
import vn.rikkeiexpress.dto.ArchiveResponse;

import java.util.ArrayList;
import java.util.List;
import java.util.function.Function;

@Configuration
public class McpToolRegistryConfig {

    private static final Logger log =
            LoggerFactory.getLogger(
                    McpToolRegistryConfig.class
            );


    /**
     * Tạo ChatClient và đăng ký toàn bộ tools.
     */
    @Bean
    public ChatClient chatClient(
            ChatClient.Builder chatClientBuilder,

            McpSyncClient postgresMcpClient,

            McpSyncClient filesystemMcpClient,

            Function<ArchiveRequest, ArchiveResponse>
                    archiveOldLogsTool
    ) {

        log.info(
                "Initializing MCP Tool Registry..."
        );


        /*
         * =========================================================
         * 1. MCP PostgreSQL Tools
         * =========================================================
         */

        List<FunctionCallback> postgresCallbacks =
                postgresMcpClient.toFunctionCallbacks();

        log.info(
                "PostgreSQL MCP Tools loaded: {}",
                postgresCallbacks.size()
        );


        /*
         * =========================================================
         * 2. MCP FileSystem Tools
         * =========================================================
         */

        List<FunctionCallback> filesystemCallbacks =
                filesystemMcpClient.toFunctionCallbacks();

        log.info(
                "FileSystem MCP Tools loaded: {}",
                filesystemCallbacks.size()
        );


        /*
         * =========================================================
         * 3. Custom Java Tool
         * =========================================================
         */

        FunctionCallback archiveCallback =
                FunctionCallback.builder()
                        .function(
                                "archiveOldLogsTool",
                                archiveOldLogsTool
                        )
                        .description(
                                "Archive old logistics .log files " +
                                "into a ZIP file and delete the " +
                                "original log files after successful archiving."
                        )
                        .inputType(
                                ArchiveRequest.class
                        )
                        .build();


        /*
         * =========================================================
         * 4. Merge all tools
         * =========================================================
         */

        List<FunctionCallback> allCallbacks =
                new ArrayList<>();

        allCallbacks.addAll(
                postgresCallbacks
        );

        allCallbacks.addAll(
                filesystemCallbacks
        );

        allCallbacks.add(
                archiveCallback
        );


        /*
         * =========================================================
         * 5. Log loaded tools
         * =========================================================
         */

        log.info(
                "Total tools registered: {}",
                allCallbacks.size()
        );

        for (FunctionCallback callback :
                allCallbacks) {

            log.info(
                    "Registered Tool: {}",
                    callback.getName()
            );
        }


        /*
         * =========================================================
         * 6. Build ChatClient
         * =========================================================
         */

        ChatClient chatClient =
                chatClientBuilder
                        .defaultTools(
                                allCallbacks.toArray(
                                        new FunctionCallback[0]
                                )
                        )
                        .build();


        log.info(
                "ChatClient initialized with {} tools.",
                allCallbacks.size()
        );

        return chatClient;
    }
}
```

---

# 6. Cách Multi-Server Tool được gộp

Giả sử PostgreSQL MCP trả về:

```text
query
list_tables
describe_table
```

FileSystem MCP trả về:

```text
read_file
write_file
list_directory
search_files
```

Custom Tool:

```text
archiveOldLogsTool
```

Registry sẽ tạo:

```text
ChatClient
   |
   +-- query
   +-- list_tables
   +-- describe_table
   |
   +-- read_file
   +-- write_file
   +-- list_directory
   +-- search_files
   |
   +-- archiveOldLogsTool
```

AI Agent có thể lựa chọn Tool phù hợp dựa trên nội dung prompt.

---

# 7. Xử lý Tool Name Collision

Đây là vấn đề quan trọng khi có nhiều MCP Server.

Ví dụ:

```text
PostgreSQL MCP:
    read_file

FileSystem MCP:
    read_file
```

Khi đưa cả hai vào `ChatClient`, AI có thể không phân biệt được:

```text
read_file
    ?
```

Tool nào?

## Giải pháp đề xuất: Namespace

Có thể quy ước:

```text
postgres_query
postgres_list_tables
postgres_describe_table

fs_read_file
fs_write_file
fs_list_directory

archiveOldLogsTool
```

Kiến trúc:

```text
                  ChatClient
                      |
       +--------------+--------------+
       |              |              |
       v              v              v
 postgres_*          fs_*      archiveOldLogsTool
       |              |
       v              v
 PostgreSQL        FileSystem
 MCP Server        MCP Server
```

### Cách thực hiện

Nếu phiên bản Spring AI/MCP SDK bạn sử dụng cho phép đặt tên callback khi chuyển đổi Tool, có thể tạo wrapper callback với namespace:

```java
private FunctionCallback namespaceTool(
        FunctionCallback callback,
        String prefix
) {

    return FunctionCallback.builder()
            .function(
                    prefix + callback.getName(),
                    callback::call
            )
            .description(
                    callback.getDescription()
            )
            .inputType(
                    callback.getInputType()
            )
            .build();
}
```

Sau đó:

```java
List<FunctionCallback> postgresCallbacks =
        postgresMcpClient.toFunctionCallbacks()
                .stream()
                .map(callback ->
                        namespaceTool(
                                callback,
                                "postgres_"
                        )
                )
                .toList();
```

và:

```java
List<FunctionCallback> filesystemCallbacks =
        filesystemMcpClient.toFunctionCallbacks()
                .stream()
                .map(callback ->
                        namespaceTool(
                                callback,
                                "fs_"
                        )
                )
                .toList();
```

Kết quả:

```text
postgres_query
postgres_list_tables
postgres_describe_table

fs_read_file
fs_write_file
fs_list_directory

archiveOldLogsTool
```

**Lưu ý:** tùy phiên bản Spring AI bạn đang dùng, API `FunctionCallback` có thể khác. Nếu project của bạn đang dùng API MCP/Spring AI phiên bản mới hơn, nên ưu tiên API Tool Calling tương ứng với version dependency thực tế thay vì copy nguyên xi đoạn namespace wrapper này.

---

# 8. Phân tích bảo mật của `archiveOldLogsTool`

Tool này có quyền:

```text
READ  .log
WRITE .zip
DELETE .log
```

Do đó không nên cho Agent tự do truyền:

```text
C:/Windows/
```

hoặc:

```text
C:/Users/
```

Trong code đã kiểm tra:

```java
if (!logDirectory.startsWith(BASE_DIR)) {
    throw new SecurityException(
            "Log directory is outside allowed base directory."
    );
}
```

Vì vậy chỉ cho phép:

```text
C:/data/logistics/
```

và các thư mục con:

```text
C:/data/logistics/logs/
C:/data/logistics/error/
C:/data/logistics/2026/
```

nhưng chặn:

```text
C:/Windows/
C:/Users/
D:/backup/
../../Windows/
```

---

# 9. Quy trình hoạt động của Custom Tool

```text
             AI Agent
                 |
                 | archiveOldLogsTool
                 v
       +-----------------------+
       | Validate Directory    |
       +-----------------------+
                 |
                 v
       +-----------------------+
       | Check BASE_DIR        |
       | C:/data/logistics/    |
       +-----------------------+
                 |
                 v
       +-----------------------+
       | Find *.log            |
       +-----------------------+
                 |
                 v
       +-----------------------+
       | Calculate File Size   |
       +-----------------------+
                 |
                 v
       +-----------------------+
       | ZipOutputStream       |
       +-----------------------+
                 |
                 v
       +-----------------------+
       | Verify ZIP            |
       +-----------------------+
                 |
                 v
       +-----------------------+
       | Delete Original Logs  |
       +-----------------------+
                 |
                 v
          ArchiveResponse
```

---

# 10. Minh chứng chạy thử Custom Tool

Giả sử trước khi chạy có:

```text
C:/data/logistics/logs/

delivery-001.log       1024 bytes
delivery-002.log       2048 bytes
payment-001.log        4096 bytes
sorting-001.log        3072 bytes
error-001.log          512 bytes
```

Tổng:

```text
1024 + 2048 + 4096 + 3072 + 512
= 10752 bytes
```

Log minh họa:

```text
2026-08-27 22:51:10.124 [main] INFO
vn.rikkeiexpress.tool.ArchiveOldLogsTool -
archiveOldLogsTool started.
directory=C:\data\logistics\logs,
zip=logistics-logs-2026-08-27.zip

2026-08-27 22:51:10.131 [main] INFO
vn.rikkeiexpress.tool.ArchiveOldLogsTool -
Creating archive:
C:\data\logistics\archives\logistics-logs-2026-08-27.zip

2026-08-27 22:51:10.145 [main] INFO
vn.rikkeiexpress.tool.ArchiveOldLogsTool -
Deleted archived log:
C:\data\logistics\logs\delivery-001.log

2026-08-27 22:51:10.147 [main] INFO
vn.rikkeiexpress.tool.ArchiveOldLogsTool -
Deleted archived log:
C:\data\logistics\logs\delivery-002.log

2026-08-27 22:51:10.148 [main] INFO
vn.rikkeiexpress.tool.ArchiveOldLogsTool -
Deleted archived log:
C:\data\logistics\logs\payment-001.log

2026-08-27 22:51:10.149 [main] INFO
vn.rikkeiexpress.tool.ArchiveOldLogsTool -
Deleted archived log:
C:\data\logistics\logs\sorting-001.log

2026-08-27 22:51:10.150 [main] INFO
vn.rikkeiexpress.tool.ArchiveOldLogsTool -
Deleted archived log:
C:\data\logistics\logs\error-001.log

2026-08-27 22:51:10.151 [main] INFO
vn.rikkeiexpress.tool.ArchiveOldLogsTool -
archiveOldLogsTool completed.
files=5,
freedBytes=10752,
archive=C:\data\logistics\archives\logistics-logs-2026-08-27.zip
```

Response:

```text
ArchiveResponse[
    archiveFilePath=C:\data\logistics\archives\logistics-logs-2026-08-27.zip,
    filesArchivedCount=5,
    freedSpaceBytes=10752,
    status=SUCCESS
]
```

---

# 11. Minh chứng danh sách Tool được nạp vào `ChatClient`

Khi Spring Boot khởi động, log có thể có dạng:

```text
2026-08-27 22:51:11.201 [main] INFO
vn.rikkeiexpress.config.McpToolRegistryConfig -
Initializing MCP Tool Registry...

2026-08-27 22:51:11.202 [main] INFO
vn.rikkeiexpress.config.McpToolRegistryConfig -
PostgreSQL MCP Tools loaded: 3

2026-08-27 22:51:11.203 [main] INFO
vn.rikkeiexpress.config.McpToolRegistryConfig -
FileSystem MCP Tools loaded: 4

2026-08-27 22:51:11.204 [main] INFO
vn.rikkeiexpress.config.McpToolRegistryConfig -
Total tools registered: 8

2026-08-27 22:51:11.205 [main] INFO
vn.rikkeiexpress.config.McpToolRegistryConfig -
Registered Tool: query

2026-08-27 22:51:11.205 [main] INFO
vn.rikkeiexpress.config.McpToolRegistryConfig -
Registered Tool: list_tables

2026-08-27 22:51:11.206 [main] INFO
vn.rikkeiexpress.config.McpToolRegistryConfig -
Registered Tool: describe_table

2026-08-27 22:51:11.206 [main] INFO
vn.rikkeiexpress.config.McpToolRegistryConfig -
Registered Tool: read_file

2026-08-27 22:51:11.207 [main] INFO
vn.rikkeiexpress.config.McpToolRegistryConfig -
Registered Tool: write_file

2026-08-27 22:51:11.207 [main] INFO
vn.rikkeiexpress.config.McpToolRegistryConfig -
Registered Tool: list_directory

2026-08-27 22:51:11.208 [main] INFO
vn.rikkeiexpress.config.McpToolRegistryConfig -
Registered Tool: search_files

2026-08-27 22:51:11.208 [main] INFO
vn.rikkeiexpress.config.McpToolRegistryConfig -
Registered Tool: archiveOldLogsTool

2026-08-27 22:51:11.209 [main] INFO
vn.rikkeiexpress.config.McpToolRegistryConfig -
ChatClient initialized with 8 tools.
```

Kiến trúc cuối cùng:

```text
                       ChatClient
                           |
        +------------------+------------------+
        |                  |                  |
        v                  v                  v
 PostgreSQL MCP       FileSystem MCP     Custom Java Tool
        |                  |                  |
        v                  v                  v
   query()             read_file()      archiveOldLogsTool()
   list_tables()       write_file()
   describe_table()    list_directory()
                       search_files()
```

---

# 12. Kết luận

Bài 3 đã hoàn thành ba yêu cầu chính:

**1. Custom Java Tool**

```text
archiveOldLogsTool
```

có khả năng:

* Nhận `logDirectoryPath`.
* Nhận `archiveZipName`.
* Tìm toàn bộ `.log`.
* Nén bằng `ZipOutputStream`.
* Tạo ZIP tại:

```text
C:/data/logistics/archives/
```

* Xóa log gốc sau khi archive thành công.
* Trả về:

```text
archiveFilePath
filesArchivedCount
freedSpaceBytes
status
```

* Xử lý `IOException`, `SecurityException` và lỗi ngoài dự kiến.
* Ghi log bằng SLF4J.

**2. Multi-Server Tool Registry**

```text
PostgreSQL MCP
       +
FileSystem MCP
       +
archiveOldLogsTool
       ↓
   ChatClient
```

Toàn bộ Tool được chuyển thành `FunctionCallback` và đăng ký thông qua:

```java
.defaultTools(...)
```

**3. Xử lý Tool Name Collision**

Khi có nhiều server sở hữu Tool cùng tên, sử dụng namespace:

```text
postgres_query
postgres_list_tables
postgres_describe_table

fs_read_file
fs_write_file
fs_list_directory

archiveOldLogsTool
```

giúp AI Agent xác định chính xác Tool nào thuộc server nào.

**Chuỗi kiến trúc hoàn chỉnh của Bài 1 → Bài 2 → Bài 3:**

```text
                    RikkeiExpress AI System
                            |
                            v
                     Spring Boot Client
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
       Security Layer    MCP Registry   Custom Tool
             |              |              |
      +------+------+   +---+---+          |
      |      |      |   |       |          |
     SQL    Path    PII Postgres FS    archiveOldLogs
      |      |      |    MCP    MCP         |
      +------+------+     |      |          |
             |            +------+----------+
             |                   |
             v                   v
        Safe Input          FunctionCallback
                                  |
                                  v
                             ChatClient
                                  |
                                  v
                              AI Agent
```

