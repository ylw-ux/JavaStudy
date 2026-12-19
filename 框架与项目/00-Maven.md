# 写在前面：后续Spring框架采用maven-3.9.9,Springboot-3.3.3为例

# 依赖的基本概念

- **库（Library）** 是已经编译好的代码集合，通常打包为 `.jar` 或 `.war` 文件，提供特定功能供其他程序调用，例如Java标准库包含文件操作、网络通信等常用功能
- **依赖（Dependency）** 则是指一个类或项目对外部类、库或框架的依赖关系。当代码使用了其他类或库提供的功能时，就形成了依赖，这可以是直接依赖（通过 `import` 导入类）或间接依赖（通过框架隐式依赖其他库）
# Maven 是什么？

**Maven** 是一个基于 Java 的开源项目管理工具，由 Apache 软件基金会开发。它通过 **项目对象模型（POM）** 的概念，帮助开发者管理项目的构建、依赖、测试、打包和部署等生命周期任务。Maven 不仅适用于 Java 项目，还支持其他语言如 C#、Ruby 和 Scala 的项目管理。
## 核心功能
Maven 的核心功能包括：
- **依赖管理**：通过配置 _pom.xml_ 文件，自动下载和管理项目所需的依赖库（如 JAR 包），避免手动添加依赖。
- **构建自动化**：支持从代码编译到打包的全流程自动化。
- **插件支持**：提供丰富的插件，用于测试、部署、生成文档等任务。
- **多模块支持**：简化大型项目中多个模块的管理。
- **仓库管理**：通过本地仓库、私服仓库和中央仓库高效管理依赖资源。

## 特点与优势
Maven 提倡 **约定优于配置** 的原则，提供标准化的项目结构和构建流程。它通过自动化和依赖管理，大幅提高了开发效率，尤其在大型项目中表现尤为突出。
Maven 是现代软件开发中不可或缺的工具，适合初学者和高级开发者使用。

**为什么学他**
> Maven是后续项目高效构建和启动的前提

# 项目中使用Maven的流程
1. 创建项目选择Maven
2. 创建完检查Setting
3. 编辑器---...文件编码(File Encoding)---属性文件的默认编码---UTF-8
4. 构建、执行、部署--- ... 构建工具---... Maven ---（patn  settings  local  repository）

# Maven 依赖导入

## 一句话理解
在 `pom.xml` 的 `<dependencies>` 中写 **Maven 坐标**，Maven 就会自动下载对应 `jar` 到本地仓库，并加入项目 classpath。

> Java 代码里该 `import` 还要 `import`；Maven 只负责把 jar 准备好。

## 1. Maven 坐标是什么
Maven 用坐标唯一定位一个 jar，类似“快递地址”。

格式：

```text
groupId:artifactId:version
```

| 字段 | 含义 | 示例 |
|---|---|---|
| groupId | 组织/公司/项目组，通常域名倒写 | `org.junit.jupiter` |
| artifactId | 项目/模块名 | `junit-jupiter` |
| version | 版本号 | `5.10.2` |

示例坐标：

```text
org.junit.jupiter:junit-jupiter:5.10.2
```

## 2. pom.xml 中怎么写依赖
`</project>`下

```xml
<dependencies>
    <dependency>
        <groupId>org.junit.jupiter</groupId> 组织坐标
        <artifactId>junit-jupiter</artifactId>  
        <version>5.10.2</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

说明：
- `<dependencies>`：可以放多个依赖。
- `<dependency>`：一个具体依赖。
- `<scope>`：可选，表示依赖作用范围。

## 3. Maven 导入流程

1. 在 `pom.xml` 写坐标。
2. Maven 先查本地仓库：`~/.m2/repository`。
3. 本地没有，就去远程仓库/中央仓库下载。
4. 下载后保存到本地仓库。
5. 项目编译、测试、运行时自动加入 classpath。

在 IDEA/Eclipse 中改完 `pom.xml` 后，点击 **Reload / 刷新 Maven**。

## 4. 常用 scope

| scope      | 作用                           |
| ---------- | ---------------------------- |
| `compile`  | 默认，编译、测试、运行都可用               |
| `test`     | 仅测试，如 JUnit                  |
| `provided` | 编译测试可用，运行由容器提供，如 servlet-api |
| `runtime`  | 运行和测试可用，编译不用，如 JDBC 驱动       |


## 5. 常见问题

- 坐标写错或版本不存在，会下载失败。
- 通常必须写 `version`；除非父 pom 的 `dependencyManagement` 已管理版本。
- 修改 `pom.xml` 后要刷新 Maven。
- 查看依赖树：

```bash
mvn dependency:tree
```

- 强制更新依赖：

```bash
mvn -U clean package
```

- 搜坐标：https://search.maven.org/

# 总结

```text
组织 + 项目 + 版本 = 唯一 jar
写进 dependencies，Maven 自动下载。
```