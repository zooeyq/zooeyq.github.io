---
title: Java 泛型笔记：类型参数、通配符和类型擦除
date: 2026-10-26 22:14:51
tags: [Java, 泛型, Java基础]
categories: [技术笔记]
---

我的 Java Web 笔记里"泛型"这一页几乎是空的，只留了一个标题。真正开始在意它，是在写 Tlias 案例的时候：Mapper 返回 `List<Emp>`、Service 返回 `PageResult<Emp>`、Controller 返回 `Result`，`Result` 里的 `data` 却是 `Object`——同一个项目里三种类型声明方式并存，用起来的感觉完全不一样。

这篇按"为什么需要 → 怎么写 → 编译期到底发生了什么 → 怎么用对"的顺序整理，例子尽量用项目里真实存在的类。

<!-- more -->

## 一、先从项目里一个真实的分页结果类看起

`src/main/java/com/njust/pojo/PageResult.java`：

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class PageResult<T> {
    private Long total;
    private List<T> rows;
}
```

这个类只做一件事：把"总记录数 + 当前页数据"打包返回给前端。关键在于它的两个属性——`total` 是固定的 `Long`，而 `rows` 的元素类型随查询对象变化：查员工时是 `List<Emp>`，查部门时就是 `List<Dept>`。所以 `rows` 声明成 `List<T>`，由使用者决定 `T` 是什么：

```java
// EmpService.java
PageResult<Emp> page(EmpQueryParam empQueryParam);

// EmpServiceImpl.java
PageHelper.startPage(empQueryParam.getPage(), empQueryParam.getPageSize());
List<Emp> empList = empMapper.list(empQueryParam);

Page<Emp> p = (Page<Emp>) empList;

return new PageResult<Emp>(p.getTotal(), p.getResult());
```

`PageResult<Emp>` 之后，`pageResult.getRows()` 直接就是 `List<Emp>`，不需要任何强制类型转换，取出来就能 `.forEach(emp -> ...)`。

如果不用泛型，`PageResult` 只能把 `rows` 声明成 `List`（原始类型）或者 `List<Object>`，那 Controller 里就得到处写 `(List<Emp>) result.getRows()`。这就是泛型存在的第一个理由，也是下面所有内容要解释的东西。

## 二、没有泛型的时候，集合是什么样的

JDK 5 之前，集合里装的全是 `Object`：

```java
List list = new ArrayList();
list.add("abc");
list.add(123);                      // 编译通过，运行时也没立刻报错
String s = (String) list.get(1);    // ClassCastException，在这里才炸
```

两个问题：

1. **类型错误直到运行时才暴露**，而且往往暴露在离出错点很远的地方（存 `123` 的地方没问题，取出来强转的地方才炸）。
2. **每次取出都要强转**，编译器帮不上任何忙。

泛型的作用就是把这类检查提前到编译期：类型参数写清楚了，放错东西当场就报错，取出时也不用再强转。

> 补充一点历史：泛型是 JDK 5 引入的，而 Java 在 1996 年就有了第一批集合类。这个"后来才加、还要兼容老代码"的背景，直接决定了下面第五节要讲的类型擦除。

## 三、泛型到底给了什么

| 收益 | 说明 |
| --- | --- |
| 类型安全 | 错误的类型在编译期就被拦下，而不是运行时抛 `ClassCastException` |
| 免强转 | `List<Emp>` 取出来就是 `Emp`，代码里不再有 `(Emp)` |
| 代码复用 | 一个 `PageResult<T>` 服务所有实体，不用给 `Emp`、`Dept` 各写一个类 |
| 表达意图 | 方法签名 `PageResult<Emp>` 一眼看出返回的是什么，比 `Object` 清楚得多 |

第三点值得强调：泛型不是"把类型检查关掉"的万能袋。`List<Object>` 和 `List<Emp>` 在运行时是同一个类，但**编译期是完全不同的类型**，这正是它比 `Object` 强的地方——既能复用，又保留了检查。

## 四、怎么写

### 4.1 泛型类

```java
public class Box<T> {
    private T value;

    public void set(T value) { this.value = value; }

    public T get() { return value; }
}
```

`T` 是类型参数，使用时才确定：

```java
Box<Emp> box = new Box<>();
box.set(emp);
```

`EmpServiceImpl` 里那句 `new PageResult<Emp>(p.getTotal(), p.getResult())` 是同一个道理，只不过 `T` 在 `PageResult` 里出现的位置是 `List<T>`。

几个语法细节：

- 类型参数可以不止一个，比如 `Map<K, V>`。
- 类型参数只能是**引用类型**。`List<int>` 不合法，要写 `List<Integer>`，自动装箱会处理剩下的。
- 静态成员不能引用类的类型参数。`PageResult` 里加一个 `private static T cache;` 会直接编译失败，因为 `T` 是"每个实例各自的类型"，静态成员没有实例。

### 4.2 泛型接口

```java
public interface Converter<T, R> {
    R convert(T source);
}
```

实现有两种写法，区别很重要：

```java
// 实现时就确定类型：这个类只能转 Emp -> String
public class EmpToStringConverter implements Converter<Emp, String> {
    @Override
    public String convert(Emp source) { return source.getName(); }
}

// 保留泛型：这个类对任何类型都通用
public class SameTypeConverter<T> implements Converter<T, T> {
    @Override
    public T convert(T source) { return source; }
}
```

项目里 `BaseMapper<T>` 属于第二种——`MyBatis` 自己也是这么设计的，后面第七节会说为什么这种设计要配合反射。

### 4.3 泛型方法

泛型方法的类型参数写在**返回值之前**，和类上的类型参数是两套东西：

```java
public static <T> T first(List<T> list) {
    return list.isEmpty() ? null : list.get(0);
}

// 调用时 T 由参数推断出来，不需要显式写
Emp e = first(empList);
```

`EmpServiceImpl` 里那个 lambda 也是类型推断的典型场景：

```java
exprList.forEach(empExpr -> empExpr.setEmpId(emp.getId()));
```

`exprList` 是 `List<EmpExpr>`，`forEach` 的参数是 `Consumer<? super EmpExpr>`，所以 `empExpr` 被推断为 `EmpExpr`，不用写成 `(EmpExpr empExpr) -> ...`。

命名习惯上，社区默认：`T`（Type）、`E`（Element，集合里最常见）、`K` / `V`（Key / Value）、`R`（Result）、`?`（未知类型）。

## 五、类型擦除：编译期的契约，运行期不存在

这是泛型最反直觉的部分。**泛型信息只存在于源码和 class 文件的签名里，运行期被擦除**：

| 声明 | 擦除后等价于 |
| --- | --- |
| `List<T>`（无界） | `List` |
| `<T extends Number> T` | `Number` |
| `<T extends Comparable<T>>` | `Comparable` |

也就是说，`List<Emp>` 和 `List<Dept>` 在 JVM 眼里是同一个类 `java.util.ArrayList`。编译器在必要的地方插入强制转换（比如 `list.get(0)` 后面悄悄补一个 `checkcast`），保证取出来的值能被当作 `Emp` 使用。

擦除带来三个后果，都会真实咬人：

**1. 不能直接创建类型参数的对象**

```java
T t = new T();          // 编译错误
T[] arr = new T[10];    // 编译错误
if (list instanceof List<Emp>) { }   // 编译错误：illegal generic type for instanceof
```

运行时根本不知道 `T` 是什么，所以这些都做不到。需要的话只能传一个 `Class<T>` 进来：

```java
public static <T> T create(Class<T> clazz) throws Exception {
    return clazz.getDeclaredConstructor().newInstance();
}
```

**2. 方法重载会冲突**

```java
void save(List<Emp> list) { }
void save(List<Dept> list) { }   // 编译错误：name clash，擦除后签名一样
```

重载看的是擦除后的签名，两个都是 `save(List)`，冲突。

**3. 运行期拿不到元素类型**

```java
List<Emp> list = mapper.list(param);
// 反射问 list 是什么类型，只能回答 ArrayList，答不出 Emp
```

这一点直接决定了 MyBatis 的用法，见第七节。

至于为什么要擦除，官方理由是**向后兼容**：JDK 5 之前已经编译好的 class 文件、已经发布的库必须还能跑，而擦除保证了泛型只是编译期的事，字节码层面不需要新的运行时支持。

## 六、有界类型参数

`<T>` 太宽，有些方法只对"能比较"或"是数字"的类型有意义：

```java
public static <T extends Comparable<T>> T max(List<T> list) {
    T max = list.get(0);
    for (T t : list) {
        if (t.compareTo(max) > 0) max = t;
    }
    return max;
}
```

`extends` 在这里表示"上界"，可以是类也可以是接口，意义都是"T 必须是它的子类型"。多个上界用 `&` 连接，且**类必须写在最前面**：

```java
<T extends Number & Comparable<T>>
```

只有这样才能在方法体里直接调用 `t.compareTo(...)`——编译器知道 `T` 至少有这个方法。

## 七、通配符：`?`、`? extends`、`? super`

通配符解决的是"我不关心具体是哪个类型，只关心它可以被当作什么用"。

| 写法 | 能读成什么 | 能写入什么 |
| --- | --- | --- |
| `List<?>` | `Object` | 只能写 `null` |
| `List<? extends Number>` | `Number` | 不能写（只知道是 Number 的某个子类） |
| `List<? super Integer>` | `Object` | 可以写 `Integer` 及其子类 |

为什么 `List<? extends Number>` 不能写：它可能是 `List<Integer>`，也可能是 `List<Double>`，往里塞一个 `Integer` 就可能污染 `List<Double>`。编译器宁可禁止。

为什么 `List<? super Integer>` 能写：它至少是 `List<Integer>` 或 `List<Object>`，写入 `Integer` 对这两种都合法。

这条规律有个好记的口诀：**PECS —— Producer Extends, Consumer Super**。作为"生产者"（你从里面读数据）用 `extends`，作为"消费者"（你往里写数据）用 `super`。JDK 里 `Collections.copy` 的签名就是标准示范：

```java
public static <T> void copy(List<? super T> dest, List<? extends T> src)
```

`dest` 是消费者所以用 `super`，`src` 是生产者所以用 `extends`。

项目里其实一直用到通配符，只是没注意。`EmpServiceImpl` 里的这句：

```java
if(!CollectionUtils.isEmpty(exprList)){
```

Spring 的签名是 `public static boolean isEmpty(@Nullable Collection<?> collection)`——它只读集合、不关心元素类型，所以用 `Collection<?>`。如果写成 `Collection<Object>`，`List<EmpExpr>` 是**传不进去**的（泛型不变性，见第九节）。

**通配符还是类型参数？** 一个粗略的判断：如果这个类型在方法体里出现多次、或者需要作为返回值类型返回，用 `<T>`；如果它只是"某个容器的元素类型"，用通配符更灵活。因为 `List<? extends Number>` 能接受 `List<Integer>`，而 `<T extends Number> void f(List<T>)` 在推断时也能接受，但两个 `List` 就不能是不同元素类型了。

## 八、回到项目：`Result` 为什么该改成 `Result<T>`

我现在的 `Result` 是这样的：

```java
@Data
public class Result {
    private Integer code; //编码：1成功，0为失败
    private String msg;   //提示信息
    private Object data;  //返回数据

    public static Result success(Object object) {
        Result result = new Result();
        result.data = object;
        result.code = 1;
        result.msg = "success";
        return result;
    }

    public static Result fail(String msg) { ... }
}
```

它能跑，Controller 里 `return Result.success(deptList)` 也没问题。但代价是：**`data` 的类型信息在源码层面彻底丢失了**。谁想拿里面的数据，只能强转：

```java
Result r = Result.success(deptList);
List<Dept> list = (List<Dept>) r.getData();   // 强转，编译器不检查
```

写成泛型版本：

```java
@Data
public class Result<T> {
    private Integer code;
    private String msg;
    private T data;

    public static <T> Result<T> success() {
        return success(null);
    }

    public static <T> Result<T> success(T data) {
        Result<T> result = new Result<>();
        result.code = 1;
        result.msg = "success";
        result.data = data;
        return result;
    }

    public static <T> Result<T> fail(String msg) {
        Result<T> result = new Result<>();
        result.code = 0;
        result.msg = msg;
        return result;
    }
}
```

Controller 不用再改返回值的形状，声明一下就行：

```java
@GetMapping
public Result<List<Dept>> list() {
    List<Dept> deptList = deptService.findAll();
    return Result.success(deptList);
}

@GetMapping("/{id}")
public Result<Dept> detInfo(@PathVariable Integer id) {
    return Result.success(deptService.getInfo(id));
}
```

**这里有个必须踩一次的坑**：类上的 `T` 不能直接被静态方法用。如果按直觉写成：

```java
public static Result<T> success(T data)   // 编译错误
```

会报 `non-static type variable T cannot be referenced from a static context`——静态方法属于类、不属于某个 `Result<T>` 实例，`T` 还没被确定。所以静态工厂方法要**自己再声明一遍**：`public static <T> Result<T> success(T data)`。看起来重复，但这是两套类型参数。

改造完的好处是具体的：

- `Result.success(deptList)` 的返回类型就是 `Result<List<Dept>>`，前端接口文档、IDE 提示、调用方都清楚里面是什么。
- 再也不用 `(List<Dept>) r.getData()`。
- 不会出现"往一个 `Result<Dept>` 里塞了 List"这种编译期能拦住的错误。

顺带说一句，`PageResult<T>` 已经是泛型的，`Result` 不是，同一个包里两种风格并存，正好能对比出差别——泛型不是"高级写法"，而是"把类型写在签名上"的成本很低、收益很直接。

## 九、几个我一开始理解错的点

**1. `List<Object>` 不是 `List<String>` 的父类型**

```java
List<Object> list = new ArrayList<String>();   // 编译错误
```

泛型是**不变**的：`String` 是 `Object` 的子类型，但 `List<String>` 不是 `List<Object>` 的子类型。如果允许，就能通过 `list.add(123)` 往一个实际装 `String` 的 `List` 里塞 `Integer`，泛型就白做了。需要"接受任意元素类型的 List"，用 `List<?>`。

**2. 数组是协变的，泛型不是，所以数组更危险**

```java
Object[] arr = new String[3];
arr[0] = 123;              // 编译通过，运行时 ArrayStoreException
```

数组在运行时会检查元素类型并抛错，泛型在编译期就拦住了。这是泛型被设计成"不变"的原因之一。

**3. 原始类型（raw type）等于放弃泛型**

```java
List list = new ArrayList();   // 只有 warning，不是 error
```

能编译，但之后的 `add`、`get` 全都不检查了。旧代码为了兼容必须允许这么写，新代码没理由这么写。

**4. `?` 不能用来 new**

```java
new ArrayList<?>();    // 编译错误
new ArrayList<>();     // 正确，菱形语法让编译器推断
```

## 十、泛型在框架里是怎么落地的

### 10.1 MyBatis：泛型帮不了它，所以必须写 `resultType`

```java
public List<Emp> list(EmpQueryParam empQueryParam);
```

方法签名里明明有 `List<Emp>`，但 XML 里还是得写 `resultType="com.njust.pojo.Emp"`。原因就是擦除：运行时 `list()` 返回值只是个 `ArrayList`，MyBatis 拿不到"元素是 Emp"这个信息，只能靠你显式告诉它（或者靠 `<resultMap>`）。

这也解释了另一个现象：MyBatis-Plus 的 `BaseMapper<T>` 能做到"不用写 resultType"，是因为它在启动时通过反射读到了子接口声明的泛型父接口（`ParameterizedType` 里的 `ActualTypeArguments`），把 `T` 解析成 `Emp` 并缓存起来。**擦除的是实例上的类型，不是 class 文件里的签名**——后者还在，反射能读，这是 `BaseMapper<T>` 能成立的前提。

### 10.2 PageHelper：泛型管不了"子类型"，还是要强转

```java
List<Emp> empList = empMapper.list(empQueryParam);
Page<Emp> p = (Page<Emp>) empList;
```

`list()` 声明返回 `List<Emp>`，但 PageHelper 实际塞回来的是 `Page<Emp>`（`Page` 继承自 `ArrayList`），只有 `Page` 才有 `getTotal()`。这里必须强转：泛型保证的是"元素类型是 Emp"，不保证"它具体是哪个 List 实现类"。所以强转前应该确认——写死依赖 PageHelper 的话没问题，如果哪天把分页插件换掉，这行就会 `ClassCastException`。

### 10.3 Jackson：`TypeReference` 就是用来绕开擦除的

反序列化 `Result<List<Dept>>` 这种嵌套泛型时，`objectMapper.readValue(json, Result.class)` 拿不到里面的 `List<Dept>`。Jackson 的做法是让你传一个匿名子类 `new TypeReference<Result<List<Dept>>>() {}`——匿名子类的泛型父类信息会保留在 class 文件签名里，反射能读到。原理和 MyBatis-Plus 解析 `BaseMapper<T>` 是同一个。

## 十一、小结

- 泛型的价值：类型安全、免强转、代码复用；`List<Object>` 和 `List<Emp>` 运行时同一个类，但编译期是不同的类型。
- 写之前先分清三处类型参数：类上的（实例用）、接口上的（实现时确定或继续传递）、方法上的（写在返回值前）。
- 擦除是"编译期契约、运行期消失"：不能 `new T()`、不能 `instanceof List<Emp>`、重载会冲突、静态成员不能用 `T`。
- 上界用 `extends`（类写最前，接口用 `&` 追加）；通配符记 PECS，读用 `extends`、写用 `super`，只读用 `?`。
- 泛型不变性：`List<String>` 不是 `List<Object>`，需要"任意元素类型"时用 `List<?>`。
- 项目里的改造顺序：`Result` → `Result<T>`（静态工厂方法要单独声明 `<T>`）；`PageResult<T>` 已经是范本。
- 框架里凡是"运行时需要知道元素类型"的地方，最终都要靠 class 文件里的泛型签名反射（MyBatis-Plus、Jackson `TypeReference`），而不是靠对象本身。

下一步想补的：把 `Result` 改成泛型后统一 Controller 的返回类型，再试试用 `TypeReference` 解析前端的嵌套 JSON。
