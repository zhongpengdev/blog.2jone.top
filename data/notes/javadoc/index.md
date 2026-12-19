---
title: IDEA自定义Javadoc方法注释
date: 2026-12-19
slug: "javadoc"
---

IDEA 默认在 Java 方法上方输入 `/**` + `Enter`，就能生成 Javadoc 注释。不过默认只有 `@param`、`@return` 等标签，想加上创建人、创建时间和自定义描述，可以通过 Live Templates 来实现。

这里记录一下 IDEA 2023 中的方法注释配置。

# 配置 Live Templates

进入 `File -> Settings -> Editor -> Live Templates`，点击 `+`，选择 `Live Template`。

| 配置项 | 内容 |
| --- | --- |
| Abbreviation | `*` |
| Description | Java方法注释 |
| Expand with | Tab |
| Applicable in | Java: Declaration, Comment |

点击底部的 `Define`（已经配置过则为 `Change`），勾选 Java 下的 `Declaration` 和 `Comment`。

## Template text

```java
**
 * Description: $END$
 *
 * @author $AUTHOR$
 * @date $DATE$$PARAMS$$RETURN$
 */
```

+ `$END$`：模板展开后光标最终停留的位置，直接填写方法描述。
+ `$AUTHOR$`：创建人。
+ `$DATE$`：创建时间。
+ `$PARAMS$`：方法形参。
+ `$RETURN$`：方法返回值。

注意开头是 `**` 而不是 `/**`。因为快捷触发方式是输入 `/*` 后按 Tab，前面的 `/` 会保留，`*` 会被模板替换。

`$PARAMS$` 和 `$RETURN$` 直接跟在 `$DATE$` 后面，因为下面的 Groovy 脚本已经处理了换行和 `*`。

## Edit Variables

点击右侧的 `Edit Variables`，分别配置这四个变量的 Expression，并勾选 `Skip if defined`。

| Name | Expression |
| --- | --- |
| AUTHOR | `"zhongpeng"` |
| DATE | `date("yyyy-MM-dd HH:mm:ss")` |
| PARAMS | 下方 Groovy 脚本 |
| RETURN | 下方 Groovy 脚本 |

### AUTHOR

```text
"zhongpeng"
```

写死自己的名字，也可以使用 `user()` 获取当前系统用户名。

### DATE

```text
date("yyyy-MM-dd HH:mm:ss")
```

### PARAMS

```groovy
groovyScript("def p = _1 == null ? '' : _1.toString(); p = p.replace('[', '').replace(']', '').trim(); return p && p != 'null' ? p.split(',').collect { '\\n * @param ' + it.trim() }.join('') : ''", methodParameters())
```

`methodParameters()` 获取方法的参数名称，Groovy 脚本将每个参数转换为一行 `@param`。没有参数则不生成。

### RETURN

```groovy
groovyScript("def r = _1 == null ? '' : _1.toString(); return r && r != 'void' && r != 'null' ? '\\n * @return ' + r : ''", methodReturnType())
```

`methodReturnType()` 获取方法的返回类型。如果是 `void`，则不需要生成 `@return`。

# 使用

点击 `Apply -> OK` 保存，在已经写好的方法上方输入 `/*`，然后按 `Tab` 键。

预期生成的效果如下：

```java
/**
 * Description:
 *
 * @author zhongpeng
 * @date 2026-12-19 10:30:00
 * @param id
 * @param name
 * @return java.lang.String
 */
public String save(String id, String name) {
    return id;
}
```

实际使用时，补充 Description、各参数的业务含义以及返回值说明。这里的返回类型只是一个自动生成的占位信息，最好改成真正的返回值说明。

# 常见问题

## 参数或返回值没有生成

`methodParameters()` 和 `methodReturnType()` 依赖当前方法上下文。不同版本或模板展开位置可能影响识别效果，不能保证在方法上方每次都能拿到正确的值。

如果没有生成，在方法或注释中按 `Ctrl + Shift + A`，搜索 `Fix Doc Comment`，让 IDEA 补齐缺失的 `@param`、`@return` 和 `@throws`。也可以先用 IDEA 自带的 `/**` + `Enter` 生成标准注释，再添加作者和日期。

## @date 出现警告

`@date` 不是标准 Javadoc 标签，标准的 `@author` 也主要用于类、接口等类型的文档，而不是方法。如果只是项目内部约定，可以将这些内容作为自定义标签；也可以直接写成普通描述，例如 `Author: ...` 和 `Created: ...`，避免 Javadoc 检查警告。`@since` 用于标记引入的版本，不应与创建日期混淆。

# 参考

+ [IntelliJ IDEA - Create live templates](https://www.jetbrains.com/help/idea/creating-and-editing-live-templates.html)
+ [IntelliJ IDEA - Live template variables](https://www.jetbrains.com/help/idea/template-variables.html)
+ [IntelliJ IDEA - Javadocs](https://www.jetbrains.com/help/idea/javadocs.html)
