# 需求文档

这是一个数据库实验，是我们学校基于这个开源的仓库进行的任务发布，不是完成当前仓库的任务。

**注意：(这是Mac系统且arm64架构，所以你不需要尝试去编译，因为目标实验环境是x64的Ubuntu系统)**

我们学校的要求如下：

## 最终测试步骤

- 构建整个项目
```shell
cd <项目根目录>
rm -rf build
mkdir build
cd build
cmake ..
make
```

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

本任务要求补全DiskManager类，其负责读写指定页面、分配页面编号，以及对文件进行操作。


需要编码的文件：src/storage/disk_manager.cpp
测试文件：src/test/storage/disk_manager_test.cpp

## 任务1.2缓冲池替换策略(20分)

需要编码的文件：src/replacer/Iru_replacer.cpp
测试文件：src/test/storage/Iru_replacer_test.cpp

## 任务1.3缓冲池管理器(40分)

需要编码的文件：src/storage/buffer_pool_manager.cpp
测试文件：src/test/storage/buffer_pool_manager_test.cpp

## 任务2.1记录操作(15分)

需要编码的文件：src/record/r_file_ handle.cpp
测试文件：src/test/storage/record_manager_test.cpp

## 任务2.2记录迭代器(15分)

需要编码的文件：src/record/rm_scan.cpp
测试文件；src/test/storage/record_manager_test.cpp


我的要求是拿到满分