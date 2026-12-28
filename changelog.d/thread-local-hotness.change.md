ARM64 两阶段转译按线程采样，减少多核执行同一段代码时对共享计数器的写入。
Sample ARM64 first-tier entries per thread to reduce shared counter writes when multiple cores run the same code.
