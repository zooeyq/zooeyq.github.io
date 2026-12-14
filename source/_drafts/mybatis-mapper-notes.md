---
title: MyBatis Mapper 笔记：#{} 与 ${}、参数传递、结果映射与动态 SQL
date: 2026-10-26 22:14:50
tags: [Java, MyBatis, Spring Boot]
categories: [技术笔记]
---

这一篇记 MyBatis 里最容易搞混的几件事——Mapper 接口和 XML 到底是怎么对上的、`#{}` 和 `${}` 差在哪、参数有几种传法、字段名对不上属性名怎么办、插入之后主键怎么回到对象上、动态 SQL 怎么写。SQL 语句本身（建表、约束、查询写法）不在本篇范围内。

内容一半来自我的 MyBatis 笔记，一半来自 Tlias 案例里真正写过的代码（包名 `com.njust`）。下面贴的代码都是从项目里抠出来的，不是凭空造的，所以顺带能看出哪些地方后来得返工。

<!-- more -->

## 一、先看真实代码：一个接口里注解和 XML 混用

`src/main/java/com/njust/mapper/EmpMapper.java`：

```java
@Mapper
public interface EmpMapper {

    @Select("select count(*) from emp e left join dept d on e.dept_id = d.id")
    public Long count();

    public List<Emp> list(EmpQueryParam empQueryParam);

    @Options(useGeneratedKeys = true, keyProperty = "id")
    @Insert("insert into emp(username, name, gender, phone, job, salary, image, entry_date, dept_id, create_time, update_time) " +
            "values (#{username}, #{name}, #{gender}, #{phone}, #{job}, #{salary}, #{image}, #{entryDate}, #{deptId}, #{createTime}, #{updateTime})")
    void insert(Emp emp);
}
```

这个接口有三个细节值得先记住：

1. **它没有实现类**，但 Service 里直接 `@Autowired` 注入就能调。
2. `count()` 和 `insert()` 把 SQL 写在注解里，`list()` 的 SQL 写在 XML 里——同一个接口混用两种写法完全没问题。
3. `insert` 的 SQL 里，列名 `entry_date` 对应的是 `#{entryDate}`。**`#{}` 里写的是实体属性名，不是数据库列名**，这一点后面还会反复出现。

`list()` 的 SQL 在 `src/main/resources/com/njust/mapper/EmpMapper.xml`：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.njust.mapper.EmpMapper">

    <select id="list" resultType="com.njust.pojo.Emp">
        select e.*, d.name deptName
        from emp e
        left join dept d on e.dept_id = d.id
        <where>
            <if test="name != null and name != ''">
                e.name like concat('%', #{name}, '%')
            </if>
            <if test="gender != null">
                and e.gender = #{gender}
            </if>
            <if test="begin != null">
                and e.entry_date &gt;= #{begin}
            </if>
            <if test="end != null">
                and e.entry_date &lt;= #{end}
            </if>
        </where>
        order by e.update_time desc
    </select>

</mapper>
```

> 一个方法只能对应一条 SQL：要么注解，要么 XML。同一个接口里混用没问题，但同一个方法如果在两处都写了，启动就会报 `Mapped Statements collection already contains value for ...`。

## 二、接口没有实现类，为什么还能调用

这是理解所有 Mapper 报错的前提。MyBatis 启动时会扫描 `@Mapper`（或 `@MapperScan` 指定的包），为每个接口用 JDK 动态代理生成一个代理对象：

```java
Proxy.newProxyInstance(interfaceClassLoader, new Class[]{mapperInterface}, new MapperProxy(...))
```

调用 `empMapper.list(param)` 的时候，代理做的事是：

1. 用 **接口全限定名 + 方法名** 拼出一个 statement id：`com.njust.mapper.EmpMapper.list`；
2. 去 `Configuration.mappedStatements` 里找这条 SQL 的定义（`MappedStatement`）；
3. 执行，并按方法声明的返回类型把 `ResultSet` 转成对象。

所以那句最经典的报错：

```
org.apache.ibatis.binding.BindingException: Invalid bound statement (not found): com.njust.mapper.EmpMapper.list
```

它的含义是**代理找不到 `com.njust.mapper.EmpMapper.list` 这条语句**，和 SQL 语法对不对、表存不存在一点关系都没有。排除方向只有三个：namespace 错了、id 和方法名不一致、XML 压根没被加载到 classpath 里。

## 三、接口和 SQL 的对应：三条约定

| 约定 | 我项目里的实际值 | 写错的后果 |
| --- | --- | --- |
| `namespace` = 接口的全限定类名 | `com.njust.mapper.EmpMapper` | `Invalid bound statement` |
| 标签的 `id` = 方法名 | `list` | 同上 |
| `resultType` / `resultMap` 与方法返回类型匹配 | `com.njust.pojo.Emp`，方法返回 `List<Emp>` | 字段映射不上，取出 null 或抛类型转换异常 |

关于第三条有个容易转不过弯的地方：方法返回 `List<Emp>`，`resultType` 写的是**元素类型** `Emp`，不是 `List<Emp>`。因为 MyBatis 知道你要 `List`（返回类型就写着），它需要知道的只是"每一行变成什么"。

**XML 到底放哪儿**，这是我这套代码里最容易被忽略的一点：

- 我放在 `src/main/resources/com/njust/mapper/EmpMapper.xml`，和接口**同包同名**，只不过根目录从 `java` 换成了 `resources`。
- 这条路径其实**不在**默认的 `mybatis.mapper-locations`（`classpath*:/mapper/**/*.xml`）范围内。它能被加载，是因为 MyBatis 会按"接口同包同名"的规则去 classpath 上找资源文件（`MapperAnnotationBuilder.loadXmlResource`）。换句话说，**同包同名本身就是一条独立的加载规则**，不是靠 `mapper-locations` 兜底。
- 另一种放法是 `src/main/resources/mapper/EmpMapper.xml`，这个位置能直接命中默认配置，也不用改任何设置。
- 千万不要把 XML 放在 `src/main/java/...` 下面。Maven 默认只把 `.java` 编译到 `target/classes`，`.xml` 不会被复制进去——代码编译、启动全都不报错，一调用就是 `Invalid bound statement`。这个坑我当初查了很久，最后发现是把 XML 和接口放一起了。

顺便：IDEA 装 MyBatisX 插件可以在接口方法和 XML 之间互相跳转，也能根据接口方法反生成 XML 里的标签，方法多了以后省事。

## 四、`#{}` 和 `${}`：一个预编译，一个字符串拼接

| 对比项 | `#{}` | `${}` |
| --- | --- | --- |
| 底层处理 | 编译成 `?`，走 `PreparedStatement` | 直接把值拼进 SQL 文本 |
| 是否预编译 | 是 | 否 |
| 值的引号 | 由 JDBC 自动处理 | 需要自己加 |
| SQL 注入 | 不会 | 有风险 |
| 性能 | 相同结构的 SQL 只编译一次 | 每次都是新 SQL，无法复用执行计划 |
| 典型用途 | 绝大多数参数 | 动态表名、动态排序字段 |

```java
// 正确的写法
@Select("select id, name, create_time, update_time from dept where id = #{id}")
Dept getById(Integer id);

// 危险的写法：如果 name 来自请求参数
// select id, name from dept where name = '${name}'
```

`${}` 的危险在于它是**文本替换**。假设拼出来的 SQL 是 `select * from user where username = '${username}'`，前端传进来的 `username` 是 `' or '1'='1`，拼完就变成 `where username = '' or '1'='1'`，条件永远成立。

还有一个更隐蔽的场景值得单独记：**`order by` 后面跟列名**。这时候参数是"列名"而不是"值"，用 `#{}` 会变成 `order by ?`，JDBC 会把 `'update_time'` 当成一个普通字符串常量塞进去——**语法没错，也不报错，但排序完全失效**。这种静默错误比报错更难查。正确做法是确认这个值不可能来自用户输入，或者用白名单：

```java
private static final Set<String> SORTABLE = Set.of("id", "name", "create_time", "update_time");

if (!SORTABLE.contains(sortField)) {
    throw new IllegalArgumentException("非法排序字段: " + sortField);
}
// 校验通过后再用 ${sortField}
```

一句话结论：**能用 `#{}` 的地方一律用 `#{}`，`${}` 只在列名、表名这类"SQL 结构"的位置上出现，并且必须校验。**

## 五、参数怎么传，取决于参数长什么样

### 5.1 单个 POJO：直接用属性名

我项目里的分页查询是这么写的：

```java
// EmpMapper.java
public List<Emp> list(EmpQueryParam empQueryParam);
```

对应的 XML 里直接写 `#{name}`、`#{gender}`、`#{begin}`、`#{end}`，没有任何 `@Param`。原因是：**只有一个参数、且不是集合或数组时，MyBatis 把这个对象整个当成参数对象**，`#{}` 里的名字就是它的属性名。

`EmpQueryParam` 长这样：

```java
@Data
public class EmpQueryParam {
    private Integer page = 1;
    private Integer pageSize = 10;
    private String name;
    private Integer gender;

    @DateTimeFormat(pattern = "yyyy-MM-dd")
    private LocalDate begin;

    @DateTimeFormat(pattern = "yyyy-MM-dd")
    private LocalDate end;
}
```

顺带一提，`@DateTimeFormat` 是 Spring 的注解，负责把请求里的 `2026-10-01` 这种字符串转成 `LocalDate`，和 MyBatis 无关。参数一多，用一个查询对象封装比在方法签名里堆一长串参数清楚得多——我原来就是 `page, pageSize, name, gender, begin, end` 六个参数，后来才改成对象的。

### 5.2 多个参数：必须 `@Param`，或者接受 `arg0`/`param1`

```java
// 不写 @Param 时，实际可用的名字是 arg0/arg1 和 param1/param2
List<Emp> findByEnameAndJob(String name, Integer job);

// 推荐：显式命名
List<Emp> findByEnameAndJob(@Param("name") String name, @Param("job") Integer job);
```

不写 `@Param` 又按名字取值，会得到这种报错：

```
org.apache.ibatis.binding.BindingException:
Parameter 'name' not found. Available parameters are [arg1, arg0, param1, param2]
```

报错信息里已经把可用名字列出来了，算是比较好查的一类。

### 5.3 单个集合：一个隐藏的坑

我项目里的批量插入是这样的：

```java
// EmpExprMapper.java
void insertBatch(List<EmpExpr> exprList);
```

注意，**没有 `@Param`**，但 XML 里写的是 `collection="exprList"`：

```xml
<insert id="insertBatch">
    insert into emp_expr(emp_id, begin, end, company, job) values
    <foreach collection="exprList" item="expr" separator=",">
        (#{expr.empId}, #{expr.begin}, #{expr.end}, #{expr.company}, #{expr.job})
    </foreach>
</insert>
```

这段代码在我这儿能跑，但换一个项目就未必。原因在 MyBatis 处理单集合参数的逻辑里：它会把集合包装成一个 Map，键是 `collection` 和 `list`（数组则是 `array`）；而 `exprList` 这个真实参数名，只有在**编译时保留了形参名**的情况下才会被一起放进这个 Map。

保留形参名靠 `-parameters` 编译参数。Spring Boot 的 parent POM 从 2.x 起默认给 `maven-compiler-plugin` 加上了它，所以我这儿 `collection="exprList"` 才有效。如果换成一个没开这个选项的父 POM，报错会是：

```
Parameter 'exprList' not found. Available parameters are [collection, list]
```

这就解释了我的笔记里为什么要专门留一条 `<parameters>true</parameters>` 和 `@Param`——**它们不是可选的风格选择，而是"参数名到底还在不在"的问题**。最稳的写法是显式加上 `@Param("exprList")`，不依赖任何编译配置：

```java
void insertBatch(@Param("exprList") List<EmpExpr> exprList);
```

## 六、结果映射：字段名对不上属性名怎么办

数据库里是 `entry_date`、`dept_id`，实体里是 `entryDate`、`deptId`。三种解法：

| 方案 | 写法 | 适用场景 |
| --- | --- | --- |
| 起别名 | `select entry_date as entryDate ...` | 个别字段、关联查询里临时改 |
| 驼峰自动映射 | `map-underscore-to-camel-case: true` | 全项目统一的下划线转驼峰 |
| 手动映射 | `@Results`/`@Result`，XML 里是 `<resultMap>` | 名字完全无关、需要类型处理器、嵌套对象 |

我的项目是**别名 + 驼峰开关一起用**：

```xml
<!-- 关联查询里 dept 表也有 name，直接起别名最省事 -->
select e.*, d.name deptName
from emp e left join dept d on e.dept_id = d.id
```

```yaml
mybatis:
  configuration:
    map-underscore-to-camel-case: true
```

- `d.name deptName`：`ResultSet` 里的列名就是别名 `deptName`，MyBatis 按名字去找 `Emp` 的 `deptName` 属性。这里不起别名是有问题的——`e.*` 和 `d.name` 都会产生一个叫 `name` 的列，后者会覆盖前者，最后员工姓名变成部门名。
- 驼峰开关负责 `entry_date → entryDate`、`dept_id → deptId` 这一类机械转换，`Emp` 里正好都是这个规律。
- 驼峰只解决"下划线怎么变驼峰"，解决不了"名字完全不同"的情况（比如列叫 `phone`、属性叫 `telephone`），也解决不了类型不匹配（比如数据库 `tinyint(1)` 和 `Boolean`）。这两种就要手动映射或类型处理器了。

`resultType` 和 `resultMap` 二选一，前者适合"列名能对上属性名"，后者适合"对不上或有嵌套"。简单查询用 `resultType` 写起来短，复杂关联用 `resultMap` 更清楚——我的项目目前只有单表加一个别名字段，所以全是 `resultType`。

## 七、插入后拿主键：`@Options`

```java
@Options(useGeneratedKeys = true, keyProperty = "id")
@Insert("insert into emp(...) values (#{username}, ...)")
void insert(Emp emp);
```

XML 里则是标签属性：`<insert id="insert" useGeneratedKeys="true" keyProperty="id">`。

它的实际用途在我项目里特别典型——新增员工要同时写两张表：

```java
@Override
public void save(Emp emp) {
    //保存基本信息
    emp.setCreateTime(LocalDateTime.now());
    emp.setUpdateTime(LocalDateTime.now());
    empMapper.insert(emp);

    //保存工作经历信息
    List<EmpExpr> exprList = emp.getExprList();
    if(!CollectionUtils.isEmpty(exprList)){
        exprList.forEach(empExpr->{
            empExpr.setEmpId(emp.getId());
        });
        empExprMapper.insertBatch(exprList);
    }
}
```

`emp.getId()` 能取到值，就是 `useGeneratedKeys` 的功劳：`emp` 的 id 是数据库自增生成的，Java 侧事先不知道，插入完成后 MyBatis 把生成的主键回填到了这个对象的 `id` 属性上，下面才能拿它去赋值 `empId`。

几个要点：

- `keyProperty` 写的是**实体属性名**，不是列名。`emp_expr` 表的关联字段叫 `emp_id`，实体属性叫 `empId`，所以要写 `empId`。
- 方法的返回值仍然是**影响行数**，主键是从参数对象上读回来的，别指望 `Long insert(...)` 直接返回 id。
- 前提是主键由数据库生成（`auto_increment`），且驱动支持 `getGeneratedKeys`（MySQL 支持）。

**返工点**：这段 `save()` 没有事务。员工插入成功、批量插入工作经历失败的时候，会留下一条没有任何工作经历的员工记录。至少应该加：

```java
@Transactional(rollbackFor = Exception.class)
```

## 八、动态 SQL：`<where>` 和 `<foreach>`

### 8.1 `<where>` 和 `<if>`

```xml
<where>
    <if test="name != null and name != ''">
        e.name like concat('%', #{name}, '%')
    </if>
    <if test="gender != null">
        and e.gender = #{gender}
    </if>
    <if test="begin != null">
        and e.entry_date &gt;= #{begin}
    </if>
</where>
```

几个细节都是从这段真实代码里长出来的：

1. `<where>` 会自动去掉开头多余的 `AND` 或 `OR`。所以第一个 `if` 里没写 `and`，后面几个都写了——如果硬要给第一个也加 `and`，`<where>` 也能剥掉，但既然要剥，不如只写在需要的地方。
2. 如果所有 `if` 都不成立，`<where>` **连 `where` 关键字都不会生成**，不会出现 `... where order by ...` 这种语法错误。这是它和直接写 `WHERE 1=1` 的区别（后者不会漏掉 where，但也不会自动去 and）。
3. `&gt;=` 和 `&lt;=` 是 XML 实体转义，因为 `<` 在 XML 里是标签开始。也可以写成 `<![CDATA[ >= ]]>`，但一段一段包起来很啰嗦，转义更清爽。
4. `like` 要用 `concat('%', #{name}, '%')`，**不能写 `%#{name}%`**——`#{}` 会被替换成 `?`，变成 `... like %?%`，那是语法错误。

### 8.2 `<foreach>`

```xml
<insert id="insertBatch">
    insert into emp_expr(emp_id, begin, end, company, job) values
    <foreach collection="exprList" item="expr" separator=",">
        (#{expr.empId}, #{expr.begin}, #{expr.end}, #{expr.company}, #{expr.job})
    </foreach>
</insert>
```

| 属性 | 作用 |
| --- | --- |
| `collection` | 要遍历的集合名。单集合参数见第 5.3 节的坑 |
| `item` | 循环变量的名字，下面 `#{expr.xxx}` 就用它 |
| `separator` | 每个元素之间的分隔符，批量 insert 用 `,` |
| `open` / `close` | 在整个循环外再包一层，比如 `open="(" close=")"`、`in (...)` |
| `index` | 遍历时的下标，List 里是序号，Map 里是键 |

批量查询常见写法：

```xml
<select id="findByIds" resultType="com.njust.pojo.Dept">
    select * from dept where id in
    <foreach collection="ids" item="id" open="(" separator="," close=")">
        #{id}
    </foreach>
</select>
```

> 上面这段的真实 SQL 里列名用了 `begin` 和 `end`，这两个在 MySQL 里是关键字。我这边没出问题，但如果哪天报语法错误，把列名用反引号包起来（`` `begin` ``）就行——这也算动态 SQL 之外的一个小常识。

## 九、我项目里几个值得返工的地方

写完回头看，有几处不算错、但以后会咬人：

1. **`Result` 用的是 `Object data`，不是泛型。** 编译期完全不知道 `data` 里装的是 `List<Dept>` 还是 `Dept`，只能靠翻代码。这个问题下一篇（泛型）专门写。
2. **`save()` 缺 `@Transactional`。** 见第七节。
3. **`application.yml` 里配了 `log-impl: org.apache.ibatis.logging.stdout.StdOutImpl`。** 调 SQL 时方便，但它直接打到 `System.out`，不受 logback 管理、不能按级别关掉，生产环境不该留着。日志那篇会写怎么改成真正的日志输出。
4. **`count()` 是遗留方法。** 后来用了 PageHelper，`page()` 里是从 `Page` 对象拿的 `getTotal()`，`count()` 已经没人调了。删掉或者留着都行，别在别处又抄一份。
5. **`@Mapper` 每个接口都标了一次。** 三个 Mapper 无所谓，到十几个的时候在启动类上写一次 `@MapperScan("com.njust.mapper")` 更省事。

## 十、小结

把这篇压缩成一张清单：

- 接口→SQL 的对应：`namespace` 写接口全限定名、`id` 写方法名、`resultType` 写元素类型。
- XML 和接口同包同名是**一条独立的加载规则**，不是靠 `mapper-locations`；放 `src/main/java` 下必踩 `Invalid bound statement`。
- `#{}` 是预编译占位符，`${}` 是字符串拼接；`${}` 只留给经过校验的列名/表名，`order by` 用 `#{}` 会静默失效。
- 单个 POJO 参数直接用属性名；多参数用 `@Param`；单个 List 参数的 `collection` 名依赖 `-parameters`，显式 `@Param` 最稳。
- 结果映射：能用别名和驼峰就别上 `resultMap`，但名字完全不同的字段只能手动映射。
- 自增主键回填用 `@Options(useGeneratedKeys = true, keyProperty = "id")`，同一张表的两步写入记得配事务。
- 动态 SQL：`<where>` 会剥离开头的 `and`、也会在条件全空时省掉 `where`；`like` 用 `concat`；XML 里 `<` 和 `>` 要转义。

下一步想整理的是：多表关联的 `association`/`collection`（员工查带工作经历列表，现在是分两次查的）、`@MapperScan` 的用法，以及 MyBatis 和 Spring 事务的关系。
