Welcome to the kaka wiki!

# 1.0.3版本

    1. 常规更新，无功能性改变。

# 1.0.2版本

    1. 增加基础类型集合类

# 1.0.1版本

    1. aop切入点pointcut表达式改为使用正则匹配。
    2. 为迎合外部使用AopFactory获得Aop实例注册切面类，故而某些集合类型改为支持并发的集合类型。
    3. 版本改为1.0.1，此版本未做大的更改，仅对aop相关功能做了重构优化和增加某些功能注释。

# 1.0.0版本

    1. 源码基于maven构建，细分为kaka-core、kaka-aopwear、kaka-test三个主模块，kaka-core为事件领域模型的核心（其中包括aop大致框架），kaka-aopwear则为kaka-core中的aop增强实现（其aop实现基于cglib，包括注解方法拦截和简单的方法切面编程）。
    2. 修复原始项目kaka-notice-lib 1.0.0所遗留的些许bug和功能增强（目前kaka-notice-lib已被覆盖，无从查阅）。
    3. 用户依然可无任何依赖的独立引入kaka-core并正常使用事件领域模型的核心功能，当引入kaka-aopwear、cglib后用户项目无需任何改动将直接支持AOP功能。
    4. kaka-core中引入Google Guava框架中的RateLimiter，为后期微服务框架实现打下基础。
    5. 应部分用户要求，实现同步或异步派发事件后可获得相应的事件处理结果，异步获取事件处理结果基于wait和notify实现。
    6. 框架使用范例移入独立模块kaka-test中。
