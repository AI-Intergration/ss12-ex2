BÀI 2: XỬ LÝ BẪY Ô NHIỄM STANDARD OUTPUT (STDIO POLLUTION)

1. Nguyên nhân kỹ thuật:
MCP Stdio dùng luồng System.out (stdout) để trao đổi gói tin JSON-RPC 2.0. Việc Spring Boot in Banner ASCII và log ra stdout làm lẫn text thô vào stream, khiến Client không thể parse JSON và ngắt kết nối ngay lập tức.

2. Bản vá Java (Tắt Banner):
package com.rikkei.mcp;

import org.springframework.boot.Banner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class LogisticsMcpServerApplication {
    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(LogisticsMcpServerApplication.class);
        app.setBannerMode(Banner.Mode.OFF);
        app.run(args);
    }
}

3. Bản vá Logback (src/main/resources/logback-spring.xml - Đẩy log sang stderr):
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <appender name="STDERR" class="ch.qos.logback.core.ConsoleAppender">
        <target>System.err</target>
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>
    <root level="INFO">
        <appender-ref ref="STDERR" />
    </root>
</configuration>

4. Giải thích cơ chế:
- stdout (FD 1) và stderr (FD 2) là 2 luồng độc lập ở cấp OS.
- MCP Client chỉ gắn bộ parse JSON vào stdout, còn stderr được dẫn ra file log debug riêng của Client.
- Nhờ đó, stdout chỉ chứa JSON-RPC sạch, còn lập trình viên vẫn đọc được log hệ thống qua stderr mà không gây lỗi giao thức.