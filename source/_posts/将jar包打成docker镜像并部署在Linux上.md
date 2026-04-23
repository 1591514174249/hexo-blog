---
title: 将jar包打成docker镜像并部署在Linux上
date: 2025-07-30 18:04:01
tags: [Docker, Java, 部署]
categories: [运维部署]
---

# 将jar包打成docker镜像并部署在Linux上

## 1. 准备工作

- 本次演示使用的 Linux 版本为 Ubuntu 22.04，使用jdk版本为1.8

## 2. 将Java项目打包成jar包

### 2.1 yaml文件样式

#### 2.1.1 pom文件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.6.4</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>
    <groupId>org.lxc</groupId>
    <artifactId>WeatherScript</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>WeatherScript</name>
    <description>WeatherScript</description>
    <properties>
        <java.version>1.8</java.version>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web-services</artifactId>
        </dependency>

        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>1.18.38</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.apache.httpcomponents</groupId>
            <artifactId>httpclient</artifactId>
            <version>4.5.13</version>
        </dependency>
        <dependency>
            <groupId>com.alibaba.fastjson2</groupId>
            <artifactId>fastjson2</artifactId>
            <version>2.0.53</version>
        </dependency>
    </dependencies>

    <build>
        <finalName>weather-info</finalName>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                    <encoding>UTF-8</encoding>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <version>2.6.4</version>
                <configuration>
                    <mainClass>org.lxc.weatherscript.WeatherScriptApplication</mainClass>
                    <excludes>
                        <exclude>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                        </exclude>
                    </excludes>
                </configuration>
                <executions>
                    <execution>
                        <id>repackage</id>
                        <goals>
                            <goal>repackage</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

#### 2.1.2 application文件

```
server:
  port: 9001
```

## 3. 将jar包上传到linux上

将jar包上传到Linux的 /tmp目录，然后mv到其他的目录。

## 4. 编写Dockerfile文件，放到jar包同一目录

```
FROM openjdk:8-jdk-alpine
MAINTAINER LXC <lf98zcxc@gmail.com>
COPY ./weather-info.jar /app.jar
WORKDIR /
EXPOSE 9001
CMD ["java", "-jar", "/app.jar"]
```

## 5. 构建镜像

在Dockerfile文件所在目录下运行指令

```
docker build -t weather-info:1.0 ./
```

## 6. 创建容器并运行

```
docker run --name weather-info -p 9001:9001 -d weather-info:1.0
```
