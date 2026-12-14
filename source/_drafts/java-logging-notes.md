---
title: Java 日志技术笔记：SLF4J、Logback 与 Spring Boot 里的日志配置
date: 2026-10-26 22:14:52
tags: [Java, 日志, SLF4J, Spring Boot]
categories: [技术笔记]
---

一开始写接口的时候，调试全靠 `System.out.println`，项目跑起来控制台一片白字，接口一多就找不到哪行是哪行。后来在控制台看到 `2026-10-26 21:03:11.402 [http-nio-8080-exec-1] INFO  com.njust.controller.DeptController-查询全部部门数据` 这种格式的输出，才知道日志是可以分级别、带线程名、还能写进文件的。

这篇整理三件事：**为什么不用 `println`**、**SLF4J / Logback / JUL / Log4j2 这几个名字到底是什么关系**、**Spring Boot 项目里日志怎么配**。例子都来自 Tlias 项目里真实存在的 `logback.xml`、`application.yml` 和 Controller。

<!-- more -->

## 一、`System.out.println` 的问题

我项目里 `DeptController` 还留着历史版本，注释掉的和新写的一目了然：

```java
@GetMapping
public Result list() {
//        System.out.println("查询全部部门数据");
    log.info("查询全部部门数据");
    List<Dept> deptList = deptService.findAll();
//        System.out.println("deptList = " + deptList);
//        System.out.println("数量：" + deptList.size());
    log.info("deptList={}", deptList);
    log.info("数量：{}", deptList.size());
    return Result.success(deptList);
}
```

`println` 能看见结果，但有六个硬伤：

| 问题 | 说明 |
| --- | --- |
| 没有级别 | 开发时的调试信息、线上真正的错误，都混在一起，没法过滤 |
| 不能按包控制 | 只想看 `com.njust.mapper` 的输出？做不到，只能一行行加/删 `println` |
| 缺上下文 | 没有时间、线程名、类名。并发时根本分不清是哪次请求打的 |
| 输出方向固定 | 只能到控制台，要留档得自己写文件，还得处理并发写、文件切割 |
| 关不掉 | 上线前忘了删，调试信息就全打到生产控制台里，还可能泄露数据 |
| 性能 | `println` 底层是同步的 `PrintStream`，每次都 flush，循环里打日志会明显拖慢 |

`e.printStackTrace()` 也是同一类问题，而且它默认打到 `System.err`，混在标准输出里更难看。

## 二、先理清几个名字：门面与实现

这四个名字经常一起出现，其实分两类：

| 类别 | 代表 | 作用 |
| --- | --- | --- |
| 日志门面（API） | **SLF4J**、JCL（Apache Commons Logging） | 只提供接口，代码里只依赖它 |
| 日志实现 | **Logback**、**Log4j2**、JUL、Log4j 1.x | 真正负责输出到哪、什么格式、怎么滚动 |

**JUL**（`java.util.logging`）是 JDK 自带的实现，零依赖，但配置能力弱、格式难定制，实际项目里很少直接用。

**Logback** 是 SLF4J 作者写的，也是 Spring Boot 的默认实现，由三部分组成：`logback-core`（核心）、`logback-classic`（实现了 SLF4J API，我们直接用这个）、`logback-access`（给 Servlet 容器做访问日志，基本用不到）。

**Log4j2** 是 Log4j 1.x 的继任者，性能尤其是异步日志比 Logback 好，配置也更灵活，适合对吞吐有要求的场景。

**为什么分成门面和实现两层？** 因为业务代码只 `import org.slf4j.Logger`，换实现时一行代码都不改，只换 pom 依赖和配置文件。反过来如果代码里直接写 `import ch.qos.logback.classic.Logger`，以后想换 Log4j2 就得改遍全项目。

还有一类东西叫**桥接**（bridge），比如 `jul-to-slf4j`、`log4j-to-slf4j`，作用是"把别的日志体系产生的日志也导到 SLF4J 这条管道上来"。Spring Boot 的日志 starter 默认就带了它们，所以第三方库即使用 JUL 或 Log4j2 打日志，最终也能落到同一个出口。

## 三、日志级别

从低到高：

| 级别 | 语义 | 典型用途 |
| --- | --- | --- |
| `TRACE` | 最细的追踪 | 极少用，排查特定问题时临时开 |
| `DEBUG` | 调试细节 | 开发期、SQL 输出、方法入参 |
| `INFO` | 正常运行的关键事件 | 启动完成、接口调用、业务状态变化 |
| `WARN` | 可以继续，但值得注意 | 参数兜底、降级、即将过期的配置 |
| `ERROR` | 出错了，需要人处理 | 异常、外部依赖失败、数据不一致 |

规则是"**门槛**"：配置的级别是门槛，只有**大于等于**门槛的日志才会输出。配 `INFO` 就看不到 `DEBUG` 和 `TRACE`，配 `DEBUG` 则四种都能看到。

两个常被忽略的点：

1. 级别关掉之后，日志语句基本不产生开销，因为 SLF4J 的占位符版本是**先判断级别、再拼字符串**。所以 `log.debug("...{}", x)` 放在高频代码里通常没问题。
2. `OFF` 和 `ALL` 不是级别而是边界值，`OFF` 表示全关，`ALL` 表示全开。

实践上：**开发用 `DEBUG`，生产用 `INFO`**（或者 `WARN`），需要时通过配置临时调某个包的级别，而不是改代码重新发版。

## 四、用 SLF4J 打日志：正确姿势和一个反例

### 4.1 拿到 Logger

两种写法，效果一样：

```java
// 手写
private static final Logger log = LoggerFactory.getLogger(DeptController.class);

// Lombok 注解，等价于上面这行
@Slf4j
public class DeptController { ... }
```

我项目里 Controller 都是 `@Slf4j`，测试类 `LogTest` 里是手写的：

```java
public class LogTest {
    private static  final Logger log = LoggerFactory.getLogger(LogTest.class);
```

几个约定：

- `static final`：Logger 是线程安全的，一个类一个就够。
- 参数用 `Xxx.class` 而不是 `this.getClass()`。后者在子类或 CGLIB 代理里会打错类名。
- 类名别写错成字符串 `"DeptController"`，一旦重命名类就不同步了。

### 4.2 占位符 `{}`，不要用 `+`

`LogTest` 里这两行正好是正反对照：

```java
// 项目里现在的写法：字符串拼接
log.info("计算结果：" + sum);

// 推荐写法
log.info("计算结果：{}", sum);
```

`+` 的问题不只是"不好看"：

- **无法提前判断级别**：`+` 会先拼好字符串，即使这条 `debug` 最终被关掉，拼接也已经发生了。循环里打日志时这个开销很可观。
- **类型信息丢失**：拼接时 `sum` 被转成字符串，日志框架没法做额外的格式化。
- `try/catch` 里打印异常时最容易写错，见下一条。

```java
// 占位符按顺序对应参数
log.debug("分页查询：page={}, pageSize={}", page, pageSize);

// 异常：最后一个参数是 Throwable 时，不要给它留 {}
try {
    deptMapper.insert(dept);
} catch (Exception e) {
    log.error("新增部门失败, dept={}", dept, e);   // 正确：e 放最后
    // log.error("新增部门失败, dept={}, e={}", dept, e);  // 错误：堆栈不会被打印
}
```

这一条我踩过：把异常对象塞进 `{}` 里，日志只剩一行 `e=java.lang.NullPointerException`，堆栈全丢了，等于没打。

### 4.3 那什么时候用 `isDebugEnabled()`？

占位符已经解决了"字符串拼接开销"的问题，所以大多数场景不需要手动判断。只有当**参数本身的计算很贵**时才需要：

```java
if (log.isDebugEnabled()) {
    log.debug("结果明细：{}", buildExpensiveDetail(empList));
}
```

`buildExpensiveDetail` 即使不打印也会被调用，这时候外层判断才有意义。

## 五、Logback 配置：逐段读我项目里的 `logback.xml`

`src/main/resources/logback.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
	<!-- 控制台输出 -->
	<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
		<encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
			<pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{50}-%msg%n</pattern>
		</encoder>
	</appender>

	<!-- 系统文件输出 -->
	<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
		<rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
			<!-- 日志文件输出的文件名, %i表示序号 -->
			<FileNamePattern>D:/tlias-%d{yyyy-MM-dd}-%i.log</FileNamePattern>
			<!-- 最多保留的历史日志文件数量 -->
			<MaxHistory>30</MaxHistory>
			<!-- 最大文件大小，超过这个大小会触发滚动到新文件，默认为 10MB -->
			<maxFileSize>10MB</maxFileSize>
		</rollingPolicy>

		<encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
			<pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{50}-%msg%n</pattern>
		</encoder>
	</appender>

	<!-- 日志输出级别 -->
	<root level="debug">
		<appender-ref ref="STDOUT" />
		<appender-ref ref="FILE" />
	</root>
</configuration>
```

Logback 的配置模型只有三个概念，理清楚就通了：

1. **appender**：日志往哪里去（控制台、文件、数据库……）。`STDOUT` 是控制台，`FILE` 是文件。
2. **encoder / layout**：怎么格式化。`PatternLayoutEncoder` 就是把一条日志事件按 `pattern` 拼成一行文本。
3. **logger / root**：哪些日志、按什么级别、交给哪些 appender。`<root>` 是所有 logger 的父节点，没有单独配置过的 logger 都继承它。

### 5.1 pattern 里的占位符

| 占位符 | 含义 |
| --- | --- |
| `%d{yyyy-MM-dd HH:mm:ss.SSS}` | 时间，精确到毫秒 |
| `%thread` | 线程名。`http-nio-8080-exec-1` 这种，并发排查必备 |
| `%-5level` | 级别，`-5` 表示左对齐、不足 5 个字符补空格，让后面的内容对齐 |
| `%logger{50}` | logger 名（通常是类全名），超过 50 字符会缩写中间部分 |
| `%msg` | 日志内容 |
| `%n` | 换行符 |

`%logger{50}-%msg` 中间的 `-` 是分隔符，没有它输出会变成 `DeptController查询全部部门数据`，很难读。

### 5.2 文件滚动策略

`RollingFileAppender` + `SizeAndTimeBasedRollingPolicy` 的组合，意思是"**按天 + 按大小**"滚动：

- `FileNamePattern` 里的 `%d{yyyy-MM-dd}` 决定按天切分，`%i` 是当天的序号（同一天超过 `maxFileSize` 就从 `tlias-2026-10-26-1.log` 变成 `-2.log`）。
- `maxFileSize=10MB`：单个文件上限，超过就换下一个序号。
- `MaxHistory=30`：只保留 30 天/份的历史文件，更早的自动删除。这个不配的话磁盘迟早被日志写满。

两个值得改的地方：

- 路径写死成 `D:/tlias-...`，换台机器、或者部署到 Linux 就没这个盘。用相对路径 `logs/tlias-...` 更好，日志会落在项目运行目录下。
- 这个文件里 `<FileNamePattern>`、`<MaxHistory>` 是大驼峰，`<maxFileSize>` 是小驼峰，同一个文件里混了两种风格。Logback 官方文档统一用小驼峰（`fileNamePattern`、`maxHistory`、`maxFileSize`），建议统一成小写，免得以后排查问题时怀疑是大小写导致某个配置没生效。

### 5.3 `<root level="debug">` 和 additivity

我现在的 root 是 `debug`，所以 `LogTest` 里的 `log.debug("开始计算...")` 能打出来。**生产环境要改成 `info`**，或者在配置里给特定包单独降级：

```xml
<logger name="com.njust.mapper" level="debug"/>
<root level="info">
    <appender-ref ref="STDOUT"/>
</root>
```

这里有一个必须知道的机制：**additivity（继承性）**。日志事件会先经过自己 logger 匹配到的 appender，再**向上冒泡**给父 logger 的 appender。所以如果给 `com.njust.mapper` 单独配了 `STDOUT`，而 root 也引用了 `STDOUT`，同一条日志会被打印两次。解决办法是加 `additivity="false"`：

```xml
<logger name="com.njust.mapper" level="debug" additivity="false">
    <appender-ref ref="STDOUT"/>
</logger>
```

## 六、Spring Boot 里为什么不用自己引依赖

项目 pom 里没有任何日志依赖：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
```

`spring-boot-starter-webmvc` 传递了 `spring-boot-starter-logging`，后者带了这么一组：

- `slf4j-api`：门面
- `logback-classic` + `logback-core`：默认实现
- `jul-to-slf4j`：把 JUL 的日志桥接过来
- `log4j-to-slf4j` + `log4j-api`：把 Log4j2 API 的日志桥接过来

所以结论是：**业务代码只需要用 SLF4J 的 API，依赖不用自己加**。反过来说，**不要手动引 `slf4j-simple`、`slf4j-log4j12` 这类实现**，那会变成 classpath 上有两个实现，直接报错（见第八节）。

### 6.1 用 application.yml 做简单配置

不用 `logback.xml` 也能调日志，`application.yml` 里这几个键就够日常用了：

```yaml
logging:
  level:
    root: info
    com.njust.mapper: debug          # 单独给 Mapper 包开 debug，看 SQL
  file:
    name: logs/tlias.log             # 同时输出到文件
  pattern:
    console: "%d{HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n"
  logback:
    rollingpolicy:
      max-file-size: 10MB
      max-history: 30
```

注意：**一旦项目里放了 `logback.xml`，Spring Boot 的默认配置就被完全接管了**，`application.yml` 里的 `logging.pattern.*` 之类会失效（因为 Logback 直接读了自己的配置文件）。两种方式选一种，别一边写 `logback.xml` 一边又疑惑 yml 里改的为什么不生效。

### 6.2 用 `logback-spring.xml` 才能用 Spring 的扩展

文件名是 `logback.xml` 时，配置文件由 Logback 自己解析，Spring Boot 不参与；改成 `logback-spring.xml`（或 `logback-spring.groovy`）后，Spring Boot 会接管解析，就能用 `<springProfile>` 和 `<springProperty>`：

```xml
<springProfile name="dev">
    <root level="debug">
        <appender-ref ref="STDOUT"/>
    </root>
</springProfile>

<springProfile name="prod">
    <root level="info">
        <appender-ref ref="FILE"/>
    </root>
</springProfile>
```

这样开发和生产可以共用一份配置，靠 `spring.profiles.active` 切换。我项目里目前只有 `logback.xml`，是个可以优化的点。

### 6.3 换成 Log4j2

需要的话，两步：排除 `spring-boot-starter-logging`，换成 `spring-boot-starter-log4j2`。如果用的是 `spring-boot-starter-webmvc` 这种会传递日志 starter 的依赖，排除要写在它下面：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-log4j2</artifactId>
</dependency>
```

然后配置文件从 `logback.xml` 换成 `log4j2-spring.xml`。业务代码不用动，因为它只 import 了 SLF4J。

## 七、日志体系的那些"历史包袱"

做笔记的时候专门记了这几个名字，因为面试和排查问题时都绕不开：

| 名字 | 状态 | 说明 |
| --- | --- | --- |
| Log4j 1.x | 2015 年 8 月宣布停止维护（EOL） | 新项目不要用 |
| Log4j2 | 活跃 | 注意版本：CVE-2021-44228（Log4Shell）影响 `log4j-core` 2.0-beta9 ~ 2.14.1，后续又有几个绕过，**至少用 2.17.1 及以上** |
| Logback | 活跃，Spring Boot 默认 | 也出过 CVE，跟版本走官方公告即可 |
| JUL | 随 JDK 走 | 用 `-Djava.util.logging.config.file` 指定 `logging.properties` |
| JCL | 随 Spring 走 | Spring 4.x 后其实已经把 JCL 挪进了 `spring-jcl`，内部桥接到 SLF4J |

还有一个跨版本的变化值得记：**SLF4J 1.7 → 2.0 换了发现机制**。1.7 靠 classpath 上 `org.slf4j.impl.StaticLoggerBinder` 这个类来绑定实现，2.x 改成 `ServiceLoader`（`META-INF/services/org.slf4j.spi.SLF4JServiceProvider`）。所以 1.x 时代的两个经典报错文本不一样：

```
# SLF4J 1.7，找不到实现
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation

# SLF4J 2.x，找不到实现
SLF4J: No SLF4J providers were found.
```

看到 `NOP` 或 `no providers` 就说明日志根本没实现，所有日志调用都是空操作——程序不报错，但什么也不打印。

## 八、我踩过的坑

**1. classpath 上有多个 SLF4J 绑定**

```
SLF4J: Class path contains multiple SLF4J bindings.
SLF4J: Found binding in [jar:file:.../logback-classic-1.5.x.jar!...]
SLF4J: Found binding in [jar:file:.../log4j-slf4j2-impl-2.x.jar!...]
```

意思是同时存在两个实现，SLF4J 只能随便挑一个。排查用 `mvn dependency:tree`（或者在 IDEA 的 Maven 面板里看），把不需要的那个 `exclude` 掉。

**2. 手动引了 `slf4j-simple`**

和上一条同源：Spring Boot 已经带了 logback，再加一个 `slf4j-simple` 就是两个绑定。日志依赖这件事上，**"少写"比"多写"安全**。

**3. `java.util.logging` 和 SLF4J 混在一个文件里**

`DeptController` 的 import 区里同时躺着这两行：

```java
import org.slf4j.LoggerFactory;
import java.util.logging.Logger;
```

实际用的是 Lombok 的 `@Slf4j` 生成的 SLF4J Logger，这两行 import 都是多余的（`log.info` 能编译通过是因为 `@Slf4j` 已经声明了 `log` 字段）。两个 `Logger` 同名、来自不同体系，很容易在自动补全时选错——选成 `java.util.logging.Logger` 就调不到 `log.info("{}", x)` 这种占位符写法（JUL 没有这套 API），排查时特别迷惑。写日志前先确认 import 的是 `org.slf4j.Logger`。

**4. MyBatis 的 SQL 日志走 `System.out`**

项目 `application.yml` 里配了：

```yaml
mybatis:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
    map-underscore-to-camel-case: true
```

`StdOutImpl` 是 MyBatis 自己的一个"实现类"，做的事就是 `System.out.println`。它能让你看到 SQL 和参数，但代价是：**完全不受 Logback 管理**——没有时间戳、不分级别、不能关、不会写进文件、也不会有 additivity 那些规则。

调通 SQL 之后应该把这一行删掉，改成标准做法：

```yaml
mybatis:
  configuration:
    map-underscore-to-camel-case: true
logging:
  level:
    com.njust.mapper: debug
```

MyBatis 在 classpath 上发现 SLF4J 时默认就会用 `Slf4jImpl`，SQL 会以 `DEBUG` 级别、按 `logback.xml` 里配的格式输出，和其他日志排在一起。这样 `logging.level` 一关，SQL 日志就一起关了。

**5. root 级别留着 `debug` 上线**

`logback.xml` 里 `<root level="debug">`，本地开发刚好，上线就会把大量调试信息写进文件，`FILE` appender 又只保留 30 份，很快会把有用的东西滚掉。上线前把 root 改成 `info`，需要看的包单独开。

## 九、清单

写日志、配日志时按这个顺序检查：

- [ ] 用 `log.info("x={}", x)` 而不是 `log.info("x=" + x)`；异常对象放在参数最后，不要塞进 `{}`。
- [ ] 一个类用的是 `org.slf4j.Logger`，不是 `java.util.logging.Logger`，也不是 Log4j 的 Logger。
- [ ] 级别用对：`error` 留给需要人处理的问题；`catch` 到异常后不要"既不打日志也不抛出"。
- [ ] 日志里不要出现密码、身份证、手机号全量、token；必须记录时脱敏。
- [ ] 循环里不打日志，或者降级到 `debug`；确实要打就带关键标识（id），别把整个集合 toString 进去。
- [ ] 生产 root 级别是 `info`，文件滚动（按天 + 大小）和历史保留都配了。
- [ ] 用 `logback-spring.xml` 而不是 `logback.xml` 时才能按 profile 切换。
- [ ] 没有手动引入第二套日志实现；`mvn dependency:tree` 里只有一个绑定。

## 十、小结

- 代码里只用 **SLF4J**（门面），实现交给 Spring Boot 的默认 **Logback**，换实现不用改业务代码。
- 级别是门槛，`DEBUG` 用于开发、`INFO` 用于生产；占位符 `{}` 让"级别关掉就不产生开销"这件事成立。
- Logback 配置就三件事：appender（输出到哪）、encoder（怎么格式化）、logger/root（谁、什么级别、发给谁）；`additivity` 决定会不会重复打印。
- `logback.xml` 一旦存在就完全接管 Spring Boot 的默认配置；要按环境切换得改名 `logback-spring.xml`。
- MyBatis 的 `StdOutImpl` 是调通 SQL 的临时工具，正式环境用 `logging.level.<mapper包>: debug` 走 SLF4J。
- 日志体系的历史包袱（Log4j 1.x EOL、Log4Shell、SLF4J 1.7/2.x 的绑定机制变化）决定了那些经典报错长什么样。

下一步想把 `logback.xml` 改成 `logback-spring.xml` + 相对路径 `logs/`，再给生产环境单独配一份只写文件、`info` 级别的配置。
