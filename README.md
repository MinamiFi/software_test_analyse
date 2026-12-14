# software_test_analyse — B3 交付包

同济大学《软件测试分析》B3 小组作业交付物。

## 文件

| 文件 | 大小 | 说明 |
|---|---|---|
| `BookMyHotel-Project-v2-with-whitebox.zip` | 72.0 MB | 组长原包 + 白盒测试补充 |

## 这个 zip 是什么

以组长交付的 `BookMyHotel-Project-v2.zip` 为底，补齐白盒测试缺口后重新打包：

- **新增 8 个文件**：圈复杂度/基本路径推导文档、3 份机读证据、4 个生成脚本
- **修改 5 个文件**：项目报告 §4.3.4、测试设计 §4.6.1、执行报告证据索引等（均为纯插入）
- **删除 0 个**，其余 9,492 个条目逐字节未变

被测系统 `app.py`、全部 262 条测试用例、PPT、讲稿均未改动。

## 核心结论

5 个后台管理函数的圈复杂度合计 `V(G) = 16`（4+4+2+4+2），三种算法逐函数一致。
17 条简单路径中 2 条可证不可行，15 条可行 + 1 条循环回边 = 16 条基本路径，
**全部被现有通过用例执行，未新增任何用例**。

## 复现

解压后：

```bash
python3 -B deployment/whitebox_cfg.py
python3 -B deployment/whitebox_path_probe.py
PYTHONPATH=deployment python3 -m pytest -q -p whitebox_trace_plugin \
    --wb-trace-out=/tmp/wb_trace.json --junitxml=/tmp/junit.xml
python3 -B deployment/whitebox_join.py
```

完整推导见包内 `assignment_docs/WHITEBOX_BASIS_PATH.md`。

## 校验

```
sha256: c632a06714a5e6e81685e6b1e35fe8e832159d98a24ab052becd41db56196e24
entries: 9505
```
