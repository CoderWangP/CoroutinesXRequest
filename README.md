# CoroutinesXRequest

[![](https://jitpack.io)](https://jitpack.io)
[![License](https://shields.io)](https://opensource.org)
[![Kotlin](https://shields.io)](https://kotlinlang.org)

**CoroutinesXRequest** 是一个基于 **Kotlin Coroutines + Retrofit** 构建的轻量级、声明式 Android 网络请求框架，支持结构化并发、DSL 语法糖、结果解包与多接口并发聚合（`zip`）。

---

## 核心特性

* **结构化并发与异常安全**：通过 `jobScope` 统一管理生命周期，隔离异常路径。
* **极简 DSL 语法糖**：提供 `launchRequest` 与 `asyncRequest`，支持链式安全解包。
* **多请求并发聚合（`zip`）**：支持并行请求、结果合并与统一异常回调。
* **零侵入 Retrofit 适配**：原生兼容 `suspend` 接口。

---

## 快速接入

1. **添加 JitPack 仓库**（在 `settings.gradle.kts` 中配置 `maven { url = uri("https://jitpack.io") }`）
2. **添加模块依赖**：
   ```kotlin
   dependencies {
       implementation("com.github.CoderWangP:CoroutinesXRequest:1.0.0")
   }
   ```

---

## 使用示例

##### API 写法

    ```
    /**
     * 查看banner
     */
    @GET("/banner/json")
    suspend fun banners2(): ApiResponse<List<Banner>>

    /**
     * 问答
     */
    @GET("/wenda/comments/1/json")
    suspend fun question2(): ApiResponse<JsonObject>
    ```

##### 1.单个请求

    ```kotlin
    jobScope {
        val result = launchRequest { API.banners2() }.getOrThrow()
    }
    ```

##### 2.多个请求

    ```kotlin
    jobScope {
        val deferred1 = asyncRequest { API.question2() }
        val deferred2 = asyncRequest { API.banners2() }
        val result1 = deferred1.getOrNull()
        val result2 = deferred2.getOrNull()
    }
    ```

##### 3.多个请求合并

    ```kotlin
    jobScope {
        val deferred1 = asyncRequest { API.banners2() }
        val deferred2 = asyncRequest { API.question2() }
        zip(deferred1, deferred2) { t1, t2, e ->
            e?.run {
                _zipResponse1.value = errorMsg ?: ""
            } ?: kotlin.run {
                _zipResponse1.value = t1?.toJson()
                _zipResponse2.value = t2?.toJson()
            }
        }
    }
    ```

---

## License
Apache License 2.0
