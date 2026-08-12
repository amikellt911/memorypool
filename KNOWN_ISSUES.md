# 已知问题：CentralCache 并发修复尚未完成

## 当前状态

本分支用于保存一次尚未完成的 `CentralCache` 并发修复尝试，不能视为已经修复，也不应直接合并到 `main`。

普通单元测试当前可以通过：

```bash
cmake -S . -B build
cmake --build build -j2
./build/unit_test
```

但是使用 ThreadSanitizer 运行多线程测试时，仍然能够稳定检测到数据竞争：

```bash
cmake -S . -B /tmp/memorypool-tsan \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_CXX_FLAGS='-fsanitize=thread -fno-omit-frame-pointer -O1' \
  -DCMAKE_EXE_LINKER_FLAGS='-fsanitize=thread'
cmake --build /tmp/memorypool-tsan -j2
TSAN_OPTIONS='halt_on_error=1' /tmp/memorypool-tsan/unit_test
```

## 这次尝试已经处理的内容

- 在 `CentralCache::fetchRange()` 中使用 `Span::lock_` 保护空闲对象链表和 `use_count`。
- 在 `CentralCache::releaseListToSpans()` 中使用同一把 Span 锁保护对象归还过程。
- 删除旧版本中“没有持有 `Span::lock_` 却调用 `unlock()`”的未定义行为。
- 在访问 `span->size_class` 前先检查 `mapAddressToSpan()` 是否返回空指针。

## 尚未解决的问题

ThreadSanitizer 报告 `Span::location` 存在数据竞争：

- `CentralCache::fetchRange()` 在 `Span::lock_` 保护下写入 `location`。
- `PageCache::deallocateSpan()` 在 `PageCache::mutex_` 保护下读取相邻 Span 的 `location`。
- 两条路径使用的是不同互斥量，因此不存在同步关系。

后续不能只在单个字段周围继续零散补锁，需要先统一 Span 状态的所有权和锁顺序。至少要一起审查：

- `CentralCache` 的 `span_lists_mutex_`
- 每个 Span 自身的 `lock_`
- `PageCache::mutex_`
- `PageCache` 合并相邻 Span 时的对象生命周期
- Span 从 CentralCache 退回 PageCache 时的状态切换

## 后续完成标准

- 普通单元测试全部通过。
- ThreadSanitizer 下的多线程、压力测试不再报告数据竞争或错误解锁。
- 明确并记录三类锁的固定获取顺序，避免修复数据竞争后引入死锁。
- 满足以上条件后，才能将本分支整理并合并回 `main`。
