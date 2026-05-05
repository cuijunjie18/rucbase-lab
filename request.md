# 需求文档

这是一个数据库实验，是我们学校基于这个开源的仓库进行的任务发布，不是完成当前仓库的任务。

我们学校的要求如下：

## 最终测试步骤

不需要编译整个项目，仅需要测试

- 任务1.1 磁盘存储管理器测试
```shell
cd build
make disk_manager_test
./bin/disk_manager_test
```

- 任务1.2缓冲池替换策略测试
```shell
cd build
make lru_replacer_test
./bin/lru_replacer_test
```

- 任务1.3缓冲池管理器测试
```shell
cd build
make buffer_pool_manager_test
./bin/buffer_pool_manager_test
```

- 任务2 记录管理器——任务2.1记录操作、任务2.2记录迭代器
```shell
cd build
make record_manager_test
./bin/record_manager_test
```

## 具体任务要求

### 任务1.1 磁盘存储管理器(10分)

已经完成

## 任务1.2缓冲池替换策略(20分)

已经完成

## 任务1.3缓冲池管理器(40分)

无法通过测试

需要编码的文件：src/storage/buffer_pool_manager.cpp
测试文件：src/test/storage/buffer_pool_manager_test.cpp

## 任务2.1记录操作(15分)

无法通过测试

需要编码的文件：src/record/r_file_ handle.cpp
测试文件：src/test/storage/record_manager_test.cpp

## 任务2.2记录迭代器(15分)

无法通过测试

需要编码的文件：src/record/rm_scan.cpp
测试文件；src/test/storage/record_manager_test.cpp


必要的时候可以修改其他文件

我的要求是拿到满分