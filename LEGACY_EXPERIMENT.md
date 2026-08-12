# 旧版高并发性能实验归档

## 定位

本分支从历史提交 `46d4b3d` 建立，用于保存一次没有完成的旧版内存池性能实验。它不是当前 `main` 的修复分支，也不应直接合并到当前代码。

## 保存内容

- 新增 `release/tests/perf_test_aggressive.cpp`。
- 增加 4、16、64 线程三档随机分配/释放压力场景。
- 对比内存池与系统 `new[]/delete[]` 的运行时间。
- 在性能路径中临时关闭大量日志，减少日志输出对测量结果的干扰。
- 在旧版 `release/CMakeLists.txt` 中增加压力测试目标。

## 已知问题

- 旧运行日志反复出现“`ThreadCache:returnToCentralCache` 链表提前结束”，说明当时的对象链表归还逻辑存在异常。
- `release/CMakeLists.txt` 对 `perf_test_aggressive` 使用了 `target_link_directories(... Threads::Threads)`；这里语义不正确，后续整理时应改为链接库目标，而不是把线程目标当作链接目录。
- 本实验基于旧目录结构和旧实现，只适合用于追溯测试思路，不能证明当前内存池实现正确。
- `release/build/`、旧二进制和运行日志均为生成产物，不在本分支中保存。

## 后续使用方式

如果以后继续研究，建议先把压力负载和指标迁移到当前 `main` 或专门的修复分支，再配合 ThreadSanitizer、固定随机种子和正确性断言运行；不要直接在这个旧分支上继续堆补丁。
