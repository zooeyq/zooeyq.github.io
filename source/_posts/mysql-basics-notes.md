---
title: MySQL 基础笔记：DDL、DML 与 DQL 常用语法整理
date: 2026-10-23 23:22:08
tags:
  - MySQL
  - 数据库
  - SQL
categories:
  - 技术笔记
---


跟着黑马做Tlias系统，现在学到了MySql部分，虽说我大二上学期就学过了，但是讲真一次认真写都没有过，基本都是AI写的，所以我觉得有必要写一篇这个的笔记，不然依旧白学。

<!-- more -->

## 一、SQL 的四类语句

SQL 语句按用途一般分成四类：

| 分类 | 全称 | 作用 | 常见关键字 |
| --- | --- | --- | --- |
| DDL | Data Definition Language，数据定义语言 | 定义数据库、表等结构 | `create`、`alter`、`drop` |
| DML | Data Manipulation Language，数据操作语言 | 增删改表中的数据 | `insert`、`update`、`delete` |
| DQL | Data Query Language，数据查询语言 | 查询数据 | `select` |
| DCL | Data Control Language，数据控制语言 | 管理用户与权限 | `grant`、`revoke` |

对于最后一类DCL语句，一般是由数据库管理员使用，我不加以展开。

## 二、DDL：数据库操作

### 1. 常用命令

```sql
-- 查询所有数据库
show databases;

-- 查询当前数据库
select database();

-- 使用/切换数据库
use db_name;

-- 创建数据库
create database [if not exists] db_name [default charset utf8mb4];

-- 删除数据库
drop database [if exists] db_name;
```

几点说明：

- `if not exists` 和 `if exists` 是可选的。加上之后，重复创建或删除不存在的库不会直接报错。
- `select database();` 返回 `null` 说明还没有 `use` 任何库。
- 字符集建议显式指定 `utf8mb4`。MySQL 里的 `utf8` 实际上最多只有 3 个字节，存不下 emoji 和一些生僻字，`utf8mb4` 才是完整的 UTF-8。

### 2. 建库时把字符集定下来

如果不指定字符集，数据库会用服务器的默认值（可以通过 `show variables like 'character_set_server';` 查看）。同一个项目里字符集不统一，后面很容易出现乱码，所以建库时写上更好：

```sql
create database demo default charset utf8mb4;
```

## 三、DDL：表操作

### 1. 创建表

```sql
create table tb_name (
    字段1 字段类型 [约束] [comment '字段1注释'],
    字段2 字段类型 [约束] [comment '字段2注释'],
    ...
) [comment '表注释'];
```

一个具体的例子：

```sql
create table emp (
    id        int          primary key auto_increment comment '主键ID',
    name      varchar(20)  not null unique          comment '姓名',
    gender    char(1)      default '男'             comment '性别',
    age       tinyint unsigned                      comment '年龄',
    salary    decimal(7,2)                          comment '薪资',
    hire_date date                                  comment '入职日期',
    dept_id   int                                   comment '部门ID'
) comment '员工表';
```

### 2. 约束

| 约束 | 描述 | 关键字 |
| --- | --- | --- |
| 非空约束 | 该字段的值不能为 `null` | `not null` |
| 唯一约束 | 该字段的所有值唯一、不重复 | `unique` |
| 主键约束 | 一行数据的唯一标识，非空且唯一 | `primary key` |
| 默认约束 | 插入数据时未指定该字段则使用默认值 | `default` |
| 外键约束 | 两张表的数据建立关联，保证一致性 | `foreign key` |

几个常见问题：

1. **一个字段能加多个约束吗？** 可以，多个约束之间用空格隔开，例如 `int not null unique`。
2. **主键自增怎么写？** 在定义主键时加 `auto_increment`，例如 `id int primary key auto_increment`。
3. **主键可以不写 `not null` 吗？** 主键本身已经包含了非空和唯一的语义，不需要重复写。

外键约束一般写在建表语句的最后：

```sql
create table emp (
    ...
    foreign key (dept_id) references dept(id)
);
```


### 3. 数据类型

**整数类型**

| 类型 | 大小（byte） | 有符号（SIGNED）范围 | 无符号（UNSIGNED）范围 |
| --- | --- | --- | --- |
| `tinyint` | 1 | -128 ~ 127 | 0 ~ 255 |
| `smallint` | 2 | -32768 ~ 32767 | 0 ~ 65535 |
| `mediumint` | 3 | -8388608 ~ 8388607 | 0 ~ 16777215 |
| `int` | 4 | -2147483648 ~ 2147483647 | 0 ~ 4294967295 |
| `bigint` | 8 | -2^63 ~ 2^63-1 | 0 ~ 2^64-1 |

**浮点与定点**

| 类型 | 大小（byte） | 说明 |
| --- | --- | --- |
| `float` | 4 | 单精度浮点数，`float(5,2)`：5 表示总长度，2 表示小数位数 |
| `double` | 8 | 双精度浮点数，`double(5,2)` 同上 |
| `decimal` | — | 小数值，精度更高，常用于金额 |

金额一律用 `decimal`。`float`、`double` 是二进制浮点，`0.1 + 0.2` 这类运算会出现精度误差，用它们存钱迟早出问题。

**字符串类型**

| 类型 | 大小 | 描述 |
| --- | --- | --- |
| `char` | 0-255 bytes | 定长字符串 |
| `varchar` | 0-65535 bytes | 变长字符串 |
| `tinyblob` / `tinytext` | 0-255 bytes | 二进制数据 / 短文本 |
| `blob` / `text` | 0-65535 bytes | 二进制数据 / 长文本 |
| `mediumblob` / `mediumtext` | 0-16777215 bytes | 二进制数据 / 中等文本 |
| `longblob` / `longtext` | 0-4294967295 bytes | 二进制数据 / 极大文本 |

`char` 和 `varchar` 的区别在于：`char` 是定长的，存 `'男'` 也会占用声明好的长度，查询时不需要计算实际长度；`varchar` 按实际内容分配空间，省内存但略慢一点。定长的字段（性别、状态码）用 `char`，长度不定的（姓名、地址）用 `varchar`。

**日期时间类型**

| 类型 | 大小（byte） | 范围 | 格式 | 描述 |
| --- | --- | --- | --- | --- |
| `date` | 3 | 1000-01-01 ~ 9999-12-31 | YYYY-MM-DD | 日期 |
| `time` | 3 | -838:59:59 ~ 838:59:59 | HH:MM:SS | 时间或持续时间 |
| `year` | 1 | 1901 ~ 2155 | YYYY | 年份 |
| `datetime` | 8 | 1000-01-01 00:00:00 ~ 9999-12-31 23:59:59 | YYYY-MM-DD HH:MM:SS | 日期时间 |
| `timestamp` | 4 | 1970-01-01 00:00:01 ~ 2038-01-19 03:14:07 | YYYY-MM-DD HH:MM:SS | 时间戳 |

`timestamp` 只占 4 个字节，但会受时区影响，而且上限是 2038 年（32 位时间戳溢出），存业务时间一般用 `datetime` 更稳妥。

**选择原则**：在满足业务需求的前提下，选占用磁盘和内存最小的类型。比如年龄用 `tinyint` 就够，没必要用 `int`；能限定长度的 `varchar(20)` 不要写成 `varchar(2000)`。

### 4. 查看与修改表结构

```sql
show tables;                 -- 查询当前数据库的所有表
desc tb_name;                -- 查询表结构
show create table tb_name;   -- 查询建表语句

alter table tb_name add 字段名 类型(长度) [comment '注释'] [约束];          -- 添加字段
alter table tb_name modify 字段名 新类型(长度);                            -- 修改字段类型
alter table tb_name change 旧字段名 新字段名 类型(长度) [comment '注释'];    -- 修改字段名和类型
alter table tb_name drop column 字段名;                                    -- 删除字段
alter table tb_name rename to 新表名;                                      -- 修改表名

drop table [if exists] tb_name;                                            -- 删除表
```

`modify` 和 `change` 很容易混：`modify` 只改类型，不改名字；`change` 名字和类型都能改，所以改名必须用 `change`。另外 `alter table ... change` 和 `modify` 在省略注释、约束时会把原来的注释和部分定义覆盖掉，改之前最好先 `show create table` 看一眼。

`drop table` 删除的是整张表（结构 + 数据），删之前确认一下没有用错库。

## 四、DML：数据的增删改

### 1. 插入数据

```sql
-- 指定字段插入（推荐）
insert into emp(name, age, salary) values ('张三', 23, 8000.00);

-- 全部字段插入（顺序必须和表结构一致）
insert into emp values (null, '李四', '男', 25, 9000.00, '2024-03-01', 1);

-- 批量插入（指定字段）
insert into emp(name, age) values ('王五', 24), ('赵六', 26);

-- 批量插入（全部字段）
insert into emp values (null, '孙七', '女', 22, 7000.00, '2024-07-01', 2),
                       (null, '周八', '男', 28, 12000.00, '2023-09-15', 1);
```

注意点：

- 指定字段插入时，字段顺序和值的顺序要一一对应，和表结构顺序无关。
- 自增主键可以传 `null`，数据库会自动生成值；也可以指定字段时干脆不写主键。
- 批量插入比一条条插入快很多，数据量大时优先用批量。

### 2. 修改数据

```sql
update tb_name set 字段名1 = 值1, 字段名2 = 值2, ... [where 条件];
```

```sql
update emp set salary = salary + 500 where dept_id = 1;
```

`where` 是可选的，但**不写 `where` 会更新整张表的所有行**。执行前先用同样的条件 `select` 一下。

### 3. 删除数据

```sql
delete from tb_name [where 条件];
```

```sql
delete from emp where id = 3;
```

⚠️ 两个容易出错的地方：

1. `delete` 的条件可以没有，没有条件时会删除整张表的所有数据（表结构还在）。
2. `delete` 不能只删除某个字段的值。如果想把某个字段置空，应该用 `update`：`update emp set salary = null where id = 3;`（前提是该字段允许为 `null`）。

顺手区分几个「删除」：

| 语句 | 删除内容 | 能否回滚 | 自增计数器 |
| --- | --- | --- | --- |
| `delete from tb` | 数据（可带条件） | 在事务中可回滚 | 不重置 |
| `truncate table tb` | 全部数据 | 不能 | 重置 |
| `drop table tb` | 表结构和数据 | 不能 | — |

平时按条件删数据用 `delete`，整表清空用 `truncate`，删表才用 `drop`。

## 五、DQL：查询数据

### 1. 完整语法

```sql
select  字段列表
from    表名列表
where   条件列表
group by 分组字段列表
having  分组后条件列表
order by 排序字段列表
limit   分页参数;
```

书写顺序和**执行顺序**并不一样，实际执行顺序大致是：

```text
from → where → group by → having → select → order by → limit
```

理解这一点，`where` 和 `having` 的区别、`select` 里的别名为什么不能在 `where` 中使用，就都能解释通了。

### 2. 基础查询

```sql
-- 查询多个字段
select name, age from emp;

-- 查询所有字段（通配符）
select * from emp;

-- 设置别名，as 可以省略
select name as 姓名, salary 薪资 from emp;

-- 去除重复记录
select distinct dept_id from emp;
```

`select *` 写起来方便，但会把不需要的字段也取回来，还会让索引覆盖失效、字段顺序依赖表结构，正式代码里建议显式列出字段。

`distinct` 作用于它后面的整个字段列表：`select distinct dept_id, gender from emp;` 去掉的是「部门和性别」这个组合的重复，而不是单独某一列的重复。

### 3. 条件查询

| 比较运算符 | 功能 |
| --- | --- |
| `>` `>=` `<` `<=` | 大于、大于等于、小于、小于等于 |
| `=` | 等于 |
| `<>` 或 `!=` | 不等于 |
| `between ... and ...` | 在某个范围之内（含最小值、最大值） |
| `in(...)` | 在列表中的值，多选一 |
| `like` 占位符 | 模糊匹配，`_` 匹配单个字符，`%` 匹配任意个字符 |
| `is null` | 是 `null` |

| 逻辑运算符 | 功能 |
| --- | --- |
| `and` 或 `&&` | 并且，多个条件同时成立 |
| `or` 或 `\|\|` | 或者，多个条件任意一个成立 |
| `not` 或 `!` | 非 |

```sql
select * from emp where age between 20 and 25;
select * from emp where age in (22, 24, 26);
select * from emp where name like '张%';
select * from emp where name like '张_';
select * from emp where salary is null;
select * from emp where age > 20 and gender = '女';
```

⚠️ 关于 `null` 的两个坑：

- 判断 `null` 只能用 `is null` / `is not null`，写成 `= null` 永远不成立（`null` 参与比较的结果是 `unknown`）。
- `and` 的优先级高于 `or`，混合使用时建议加括号，比如 `where (a = 1 or b = 2) and c = 3`。

### 4. 聚合函数与分组查询

聚合函数把一列数据当作整体做纵向计算：

| 函数 | 功能 |
| --- | --- |
| `count` | 统计数量 |
| `max` | 最大值 |
| `min` | 最小值 |
| `avg` | 平均值 |
| `sum` | 求和 |

```sql
select count(*) from emp;
select avg(salary) from emp;
select max(salary), min(salary) from emp;
```

聚合函数会忽略 `null`：`count(*)` 统计的是行数，`count(字段)` 统计的是该字段非 `null` 的行数，两者结果可能不同；`avg(字段)` 也不会把 `null` 算进分母。

分组查询的语法：

```sql
select 字段列表 from 表名 [where 条件列表] group by 分组字段名 [having 分组后过滤条件];
```

```sql
-- 统计每个部门的平均薪资
select dept_id, avg(salary) from emp group by dept_id;

-- 平均薪资超过 10000 的部门
select dept_id, avg(salary) from emp group by dept_id having avg(salary) > 10000;
```

### 5. `where` 和 `having` 的区别

1. **执行时机不同**：`where` 在分组之前过滤，不满足条件的行不参与分组；`having` 在分组之后对结果进行过滤。
2. **判断条件不同**：`where` 不能对聚合函数做判断，`having` 可以。

还有一个限制：分组之后，`select` 后面的字段列表只能是分组字段或者聚合函数，写其他字段没有意义（MySQL 5.7 之后默认开启 `ONLY_FULL_GROUP_BY`，直接报错）。

### 6. 排序与分页

```sql
-- 按薪资升序（asc 默认，可省略）
select * from emp order by salary;

-- 按薪资降序
select * from emp order by salary desc;

-- 多字段排序：先按部门升序，部门相同时按薪资降序
select * from emp order by dept_id asc, salary desc;
```

```sql
-- 分页：limit 起始索引, 每页条数
select * from emp limit 0, 5;   -- 第 1 页
select * from emp limit 5, 5;   -- 第 2 页
```

起始索引从 `0` 开始，计算公式是 **起始索引 = （页码 - 1）× 每页条数**。`limit 5` 等价于 `limit 0, 5`。

⚠️ `limit` 分页依赖排序结果的稳定性：如果不加 `order by`，数据库返回的顺序是不确定的，翻页时可能出现重复或漏掉数据，所以分页查询一般都要配合 `order by` 使用。

### 7. 组合起来看

```sql
-- 查询薪资高于 8000 的男性员工，按部门分组，统计人数，
-- 只保留人数大于 2 的部门，按人数降序，取前 3 条
select dept_id, count(*) as 人数
from emp
where salary > 8000 and gender = '男'
group by dept_id
having count(*) > 2
order by 人数 desc
limit 3;
```

把各个子句按顺序填进去，再对照上面的执行顺序，语句就不容易写错了。

## 六、小结

以下就是一些总结了，学完这些，我就一个感想：还是Ai好使。

1. **语句的归类和作用范围**：DDL 改结构、DML 改数据、DQL 查数据，先分清在改什么。
2. **执行顺序**：记住 `from → where → group by → having → select → order by → limit`，很多「为什么这么写不行」的问题就有答案了。
3. **安全习惯**：`update`、`delete` 先写 `where` 并先用 `select` 验证条件；金额用 `decimal`；字符集用 `utf8mb4`。

笔记里还写的索引、事务、多表连接（`join`）和 DCL 权限管理，等我遇到了再来写。
