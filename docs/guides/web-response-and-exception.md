# Web 接口响应与异常处理规范

## 1. 概述

本规范适用于 `svc/` 下全部模块的 HTTP 接口响应与错误处理。内容覆盖响应模型、异常模型、处理链路、接入方式与已知限制。

第 5 章的行为对照表在 Spring Boot 3.2.5 与仓库内 starter 上实测获得。实现变动后须重新核对。

术语见 `GLOSSARY.md`：`ApiResult`、`ApiStatus`、`ErrorCode`、`BaseException`、`ApiFormat`。

系统由三个角色构成：

- **响应模型**：规定返回体结构、状态码来源与错误码取值。
- **异常模型**：规定代码如何声明失败，以及失败所携带的信息。
- **处理链路**：把异常转换为响应，并把普通返回值包装为响应。

## 2. 响应模型

### 2.1 ApiResult

统一返回体，位于 `starter/web` 的 `model` 包。

```json
{
  "status": 404,
  "data": null,
  "error": {
    "code": "WEB_1007",
    "message": "请求资源不存在",
    "path": "/order/1",
    "moreInfo": "order 42 not found"
  }
}
```

字段约束：

- `status` 与 HTTP 状态码一致，由处理链路写回响应头。
- `data` 与 `error.moreInfo` 标注 `@JsonInclude(NON_NULL)`，值为 null 时字段不出现。
- `error.path` 由处理链路统一填写，业务代码不得自行设置。

静态方法三个：`ok(data)` 状态码 200；`error(code)` 状态码取自 `code.getStatus()`；`of(code, data)`。

链式方法三个：`status(int)`、`path(String)`、`moreInfo(String, Object...)`。

`path()` 与 `moreInfo()` 仅在 `error != null` 时生效。对 `ApiResult.ok(...)` 调用不产生任何效果，详见第 7 章。

### 2.2 ApiStatus

HTTP 状态码常量接口，位于 `common` 的 `consts` 包。取值如下：

| 常量 | 值 |
|---|---|
| `OK` | 200 |
| `BAD_REQUEST` | 400 |
| `NO_AUTHENTICATION` | 401 |
| `NO_AUTHORITY` | 403 |
| `NOT_FOUND` | 404 |
| `BAD_REQUEST_METHOD` | 405 |
| `NOT_SUPPORT` | 410 |
| `TOO_MANY_REQUESTS` | 429 |
| `SERVER_ERROR` | 500 |
| `INVALID_AGENT` | 502 |
| `SERVER_UNAVAILABLE` | 503 |
| `AGENT_TIMEOUT` | 504 |

`ApiStatus` 只作为 `ErrorCode.getStatus()` 的返回值来源。其他位置不得硬编码状态码数字。

### 2.3 ErrorCode

错误码接口，位于 `common` 的 `enums` 包。由枚举实现。

| 方法 | 默认值 |
|---|---|
| `getCode()` | `"UNKNOWN"` |
| `getMessage()` | `"未知错误"` |
| `getStatus()` | `500` |

接口自带匿名实现 `ErrorCode.UNKNOWN`，用于无具体错误码的兜底场景。

不覆盖 `getStatus()` 时状态码为 500。

## 3. 异常模型

### 3.1 异常层次

全部业务与组件异常继承 `BaseException`。`BaseException` 的 message 支持 hutool `StrUtil.format` 模板，例如 `"order {} not found"`。

```
RuntimeException
└── BaseException
    ├── GeneralException        携带 ErrorCode 与 moreInfo
    ├── RateLimitException      限流切面抛出
    ├── ExtensionException      Extension 内部使用
    ├── HelperException         工具类内部使用
    ├── DLCacheException        cache starter 内部使用
    ├── RedisLockException      cache starter 内部使用
    ├── RedisMessageException   cache starter 内部使用
    └── DynamicDsException      datasource starter 内部使用
```

只有 `GeneralException` 携带 `ErrorCode`，也只有它会被翻译为含具体错误码的响应。

其余异常表示组件内部错误，进入处理链路后统一归为 `UNKNOWN` / 500。`RateLimitException` 例外，由 `WebExceptionAdvisor` 单独处理为 429。

### 3.2 GeneralException

字段两个：`errorCode`、`moreInfo`。

`getMessage()` 的格式固定为 `[CODE:message]moreInfo`，例如 `[WEB_1007:请求资源不存在]order 42 not found`。

工厂方法按下表选择：

| 场景 | 用法 |
|---|---|
| 有错误码，需补充上下文 | `GeneralException.of(OrderErrorEnum.NOT_FOUND, "id={}", id)` |
| 有错误码，不补充上下文 | `GeneralException.of(OrderErrorEnum.NOT_FOUND, "")` |
| 有错误码，带 cause | `GeneralException.of(OrderErrorEnum.NOT_FOUND, cause)` |
| 无合适错误码 | `GeneralException.of("order {} not found", id)`，得到 `UNKNOWN` / 500 |

## 4. 处理链路

### 4.1 处理顺序

```
Controller 抛出异常
      │
      ▼
ExceptionHandlerExceptionResolver
      ├─ WebExceptionAdvisor（@Order(HIGHEST_PRECEDENCE)）  框架异常 → WebErrorEnum
      └─ GeneralExceptionAdvisor                            GeneralException、兜底 Exception
                                          │
                                          ▼ 返回 ApiResult
                              ApiResultAdvisor（ResponseBodyAdvice）
                              ├─ body 已是 ApiResult → 写入状态码、补充 path
                              └─ 标注 @ApiFormat(true) → 包装为 ApiResult.ok(body)

Controller 正常返回 → 同样经过 ApiResultAdvisor
```

三个组件的职责划分：

- `WebExceptionAdvisor`：把 Spring MVC 自身抛出的异常翻译为 `WebErrorEnum`。
- `GeneralExceptionAdvisor`：处理业务抛出的 `GeneralException`，以及未被其他处理器接收的 `Exception`。
- `ApiResultAdvisor`：不处理错误，只决定返回体结构与 HTTP 状态码。

### 4.2 WebExceptionAdvisor

标注 `@Order(HIGHEST_PRECEDENCE)`，优先级最高。映射关系如下：

| 接收的异常 | 转换结果 |
|---|---|
| `RateLimitException` | `WEB_1005` / 429，`moreInfo` 固定为「请稍后再尝试访问」 |
| `BindException`（`@Valid` 校验失败） | `WEB_1000` / 400，`moreInfo` 为 `[字段]提示` 逗号拼接 |
| `ValidationException` | `WEB_1000` / 400，`moreInfo` 为异常 message 原文 |
| `ServletRequestBindingException` | `WEB_1001` / 400 |
| `HttpMessageNotReadableException` | `WEB_1002` / 400 |
| `HttpMediaTypeNotSupportedException` | `WEB_1003` / 400 |
| `TypeMismatchException` | `WEB_1004` / 400 |
| `HttpRequestMethodNotSupportedException` | `WEB_1006` / 400，见 7.1 |
| `NoResourceFoundException` | `WEB_1007` / 404 |

后六项由 `MVC_EXP_CODE_MAP` 匹配，匹配方式为 `isAssignableFrom`。新增映射在该表中增加一行。

### 4.3 GeneralExceptionAdvisor

两个处理方法：

- `GeneralException` → `ApiResult.error(e.getErrorCode()).moreInfo(e.getMoreInfo())`
- `Exception`（兜底）→ `ApiResult.error(ErrorCode.UNKNOWN).moreInfo(e.getMessage())`

两者均以 `log.error` 记录 URI 与堆栈。

`WebErrorEnum.RES_BODY_NULL` 在此处被特判为直接返回 `ApiResult.ok(null)`，且不记录日志。该分支实际不可达，见 7.2。

### 4.4 ApiResultAdvisor

实现 `ResponseBodyAdvice`，`supports()` 恒返回 `true`，即每个返回体都会经过该组件。处理分两条分支：

1. `body instanceof ApiResult`：以 `body.getStatus()` 写入 HTTP 状态码，并补充 `path`。此分支不检查 `@ApiFormat`。
2. 其他情况：按方法优先、类兜底的顺序检查 `@ApiFormat`。未标注或标注 `false` 时原样返回；标注 `true` 时包装为 `ApiResult.ok(body)`，状态码写 200。

`String` 类型返回值在第 2 条分支中有特殊处理：Content-Type 改为 `application/json`，body 由 `JacksonUtil.toJson(...)` 转为 JSON 字符串。原因是 String 走 `StringHttpMessageConverter`，直接返回对象会触发转换错误。

### 4.5 注册机制

`starter/web` 源码中没有 `resources` 目录，也没有手写的 `AutoConfiguration.imports`。

三个 Advisor 由 mica-auto 在编译期根据源码注解生成 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 与 `spring.factories`。

因此在本仓库的 starter 内，添加 `@RestControllerAdvice` 或 `@Component` 即可生效，无需额外注册文件。`server/main` 的 `@SpringBootApplication` 只扫描 `com.github.cadecode.xboot.main`，扫描不到 starter 的包。

## 5. 行为对照表

| 触发方式 | HTTP | code | message | moreInfo |
|---|---|---|---|---|
| 标注 `@ApiFormat`，返回 Map | 200 | — | — | `data` 为原对象 |
| 未标注 `@ApiFormat` | 200 | — | — | 不包装，body 原样 |
| 标注 `@ApiFormat`，返回 String | 200 | — | — | `data` 为字符串，Content-Type 为 json |
| 直接 `return ApiResult.error(...)` | 取自 `getStatus()` | 枚举值 | 枚举值 | 自行填写 |
| `throw GeneralException.of(errorCode, "id={}", id)` | 取自 `getStatus()` | `errorCode.getCode()` | `errorCode.getMessage()` | `id=42` |
| `throw GeneralException.of("order {} not found", 42)` | 500 | `UNKNOWN` | 未知错误 | `order 42 not found` |
| 抛出 `NullPointerException` | 500 | `UNKNOWN` | 未知错误 | 异常 message |
| `GET /x?n=abc`（`n` 为 int） | 400 | `WEB_1004` | 参数类型转换错误 | Spring 转换报错信息 |
| `@Valid` 校验失败 | 400 | `WEB_1000` | 参数校验不通过 | `[name]name 不能为空,[size]size 最小是 1` |
| POST 请求只支持 GET 的路径 | 400 | `WEB_1006` | 请求方法不支持 | `Request method 'POST' is not supported` |
| 访问不存在的路径 | 404 | `WEB_1007` | 请求资源不存在 | `No static resource xxx.` |
| `@RateLimit` 超限 | 429 | `WEB_1005` | 请求已被限流 | 请稍后再尝试访问 |
| `return ApiResult.ok(null)` | 200 | — | — | body 为 `{"status":200}` |
| 返回 `null` | 200 | — | — | 空 body，见 7.2 |
| `ApiResult.of(null, data)` | 500 | `UNKNOWN` | 未知错误 | `Cannot invoke "java.lang.Integer.intValue()" ...`，见 7.3 |

## 6. 接入规范

### 6.1 定义错误码

在模块的 `enums` 包下新建枚举，实现 `ErrorCode`：

```java
@Getter
public enum OrderErrorEnum implements ErrorCode {

    ORDER_NOT_FOUND("ORDER_1001", "订单不存在") {
        @Override
        public int getStatus() {
            return ApiStatus.NOT_FOUND;
        }
    },
    ORDER_ALREADY_PAID("ORDER_1002", "订单已支付") {
        @Override
        public int getStatus() {
            return ApiStatus.BAD_REQUEST;
        }
    };

    private final String code;
    private final String message;

    OrderErrorEnum(String code, String message) {
        this.code = code;
        this.message = message;
    }
}
```

约束如下：

- `code` 前缀使用模块名大写，后接四位数字，例如 `WEB_1000`、`ORDER_1001`。前缀不得重复，否则调用方的判错逻辑会混淆。
- `message` 为面向使用者的短句，不携带参数。参数放入 `moreInfo`。
- 仅在需要非 500 状态码时覆盖 `getStatus()`。
- 不得在业务代码中直接创建 `ErrorCode` 的匿名实现，一律通过枚举。

### 6.2 抛出业务异常

```java
Order order = orderMapper.selectById(id);
if (order == null) {
    throw GeneralException.of(OrderErrorEnum.ORDER_NOT_FOUND, "id={}", id);
}
```

约束如下：

- 业务失败一律使用 `GeneralException.of(errorCode, ...)`。不得使用 `RuntimeException` 或 `IllegalArgumentException` 表达业务错误，否则响应为 `UNKNOWN` / 500，调用方无法判定错误类型。
- 只有在确实没有合适错误码时才使用 `GeneralException.of("...")`。该写法表示错误码缺失，需要补齐。
- `message` 与 `moreInfo` 同时进入响应体与日志。不得写入密码、token 等敏感数据。
- 存在 cause 时必须传入（`GeneralException.of(errorCode, cause)`），否则堆栈在业务层断开。

### 6.3 直接返回 ApiResult

仅用于不通过抛异常表达的场合，例如：

- 分页或聚合结果中部分子项失败，需要把失败信息放入响应体。
- 工具类或切面中已确定返回值，抛异常不便。

直接返回时，`ApiResult.error(code)` 的状态码取自枚举，不得再调用 `.status(...)` 覆盖。

### 6.4 使用 @ApiFormat

- 类上标注 `@ApiFormat`（默认 `true`）时，该类的返回值全部包装；方法上标注 `@ApiFormat(false)` 时，该方法不包装。
- 未标注时不包装。新接口如需统一返回体，应把注解标注在 Controller 类上。
- 返回 `ApiResult` 的方法不受该注解影响，走第 4.4 节分支 1。
- 需要返回无数据的成功响应时，写 `return ApiResult.ok(null)`，得到 `{"status":200}`。不得 `return null`。

### 6.5 日志约定

处理链路已以 ERROR 级别记录 URI 与堆栈。业务代码不得在 `log.error(...)` 之后再 `throw`，否则一次错误产生两份堆栈。

需要额外的排查信息（id、参数）时，写入 `moreInfo`。该字段同时进入响应体与处理链路的日志。

## 7. 已知限制

### 7.1 请求方法不支持返回 400 而非 405

`WebErrorEnum.METHOD_NO_SUPPORT` 显式把状态覆盖为 `ApiStatus.BAD_REQUEST`，实测返回 400 + `WEB_1006`。

如需返回 405，须修改该枚举。修改前须确认调用方当前是否按 400 判定。

### 7.2 返回 null 不触发 RES_BODY_NULL

`ApiResultAdvisor` 中原本设计为：`@ApiFormat` 接口返回 null 时抛出 `GeneralException(RES_BODY_NULL)`，再由 `GeneralExceptionAdvisor` 特判为 `ApiResult.ok(null)`。

实测（Spring 6.1.6）：返回值为 null 时，Spring 不进入 `beforeBodyWrite`，`ResponseBodyAdvice` 完全未被调用。结果为 200 + `Content-Length: 0` + 无 Content-Type。`RES_BODY_NULL` 分支不可达。

结论：不得依赖该特判。需要返回空数据时，显式写 `ApiResult.ok(null)`。

### 7.3 path() 与 moreInfo() 为空操作

`ApiResult.path()` 与 `moreInfo()` 内部均有 `if (error != null)` 判断。对 `ApiResult.ok(x)` 调用时不产生任何效果。

对 `ApiResult.of(null, x)` 调用时问题更严重：`of()` 在 code 为 null 时不设置状态码，`ApiResultAdvisor` 拆箱 `getStatus()` 时抛出 NPE，最终响应为 500 + `Cannot invoke "java.lang.Integer.intValue()"`。该结果已实测确认。

### 7.4 所有错误均以 ERROR 级别记录

404、参数校验失败、429 均以 `log.error` 并附带完整堆栈，已实测。

该行为会抬高生产环境的 ERROR 计数。改进方向是在 `WebExceptionAdvisor` 中按状态码分级：400 与 404 降为 WARN，5xx 保持 ERROR。目前尚未实现。

### 7.5 专用异常到 HTTP 层统一为 UNKNOWN

`DLCacheException`、`RedisLockException`、`DynamicDsException` 等没有 `ErrorCode`，由 `GeneralExceptionAdvisor` 兜底处理。

响应中的 code 为 `UNKNOWN`，状态为 500，`moreInfo` 为异常 message。这是有意设计：它们表示组件内部错误，不表示业务错误。排查时无法从响应体区分来自哪个组件。

### 7.6 调用方的判错依据

调用方只依据 `error.code` 与 `status` 两个字段判定错误类型。

`message` 与 `moreInfo` 面向人工阅读，文案可能调整，不得写入前端判定逻辑。

## 8. 禁止事项

- 不得新增 `@ExceptionHandler(Exception.class)`，该处理器会接管兜底职责。
- 不得在 Controller 中 `try/catch` 后返回 `ApiResult.error(ErrorCode.UNKNOWN)`。该写法会吞掉堆栈。
- 不得使用 `RuntimeException` 或 `IllegalArgumentException` 表达业务错误。
- 不得使用 `ApiResult.of(null, data)`，见 7.3。
- 不得为业务错误新增 `BaseException` 子类。新异常类没有 `ErrorCode`，在 HTTP 层仍为 `UNKNOWN`。
- 不得手工填写 `ApiResult` 的 `path`。
- 不得在 `log.error(...)` 之后再 `throw`，见 6.5。

## 9. 检查清单

- [ ] 业务失败抛出的是 `GeneralException`，错误码来自本模块的 `ErrorCode` 枚举
- [ ] 错误码前缀未与其他模块重复
- [ ] 需要非 500 状态码的枚举已覆盖 `getStatus()`
- [ ] `moreInfo` 中不含密码、token 等敏感数据
- [ ] Controller 中没有自行编写的 `@ExceptionHandler`
- [ ] 返回空数据使用 `ApiResult.ok(null)`，未使用 `return null`
- [ ] 未使用 `ApiResult.of(null, x)`，或已改为 `ApiResult.ok(x)`
- [ ] 业务代码中没有 `log.error` 后立即 `throw` 的重复记录
