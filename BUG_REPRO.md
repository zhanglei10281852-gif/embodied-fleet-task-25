# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

维护交接单确认一次后再次确认仍返回成功，没有按状态机拒绝重复操作。请修复确认流程的状态与版本防护，使第二次调用返回 invalid transition。生产实现按需收敛，测试文件不可修改；重复提交验证不得跳过，错误分类断言也不能放宽。

## 含 Bug 版本

- 仓库：zhanglei10281852-gif/embodied-fleet-task-25
- 仓库地址：https://github.com/zhanglei10281852-gif/embodied-fleet-task-25.git
- parent SHA：bb80eaf329da7e39a0dd70622bc833ee51d3209d

## 复现步骤

```bash
git clone -- https://github.com/zhanglei10281852-gif/embodied-fleet-task-25.git bug-repro
cd bug-repro
git checkout --detach bb80eaf329da7e39a0dd70622bc833ee51d3209d
go test ./internal/handover -run ^TestHandover_ConfirmReject_AlreadyConfirmed$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/handover -run ^TestHandover_ConfirmReject_AlreadyConfirmed$ -count=1
--- FAIL: TestHandover_ConfirmReject_AlreadyConfirmed (0.01s)
    handover_test.go:101: expected error confirming already-confirmed
FAIL
FAIL	github.com/zhanglei10281852-gif/embodied-fleet-go/internal/handover	0.009s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/handover -run ^TestHandover_ConfirmReject_AlreadyConfirmed$ -count=1
--- FAIL: TestHandover_ConfirmReject_AlreadyConfirmed (0.23s)
    handover_test.go:101: expected error confirming already-confirmed
FAIL
FAIL	github.com/zhanglei10281852-gif/embodied-fleet-go/internal/handover	0.427s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

pending 交接单首次确认应正常进入 confirmed，再次确认必须返回错误且 apperr.IsInvalidTransition 为 true，状态和版本防护不能允许重复成功。带 -race 的定向验证须从红转绿，handover 包及全量回归通过，重复确认测试和错误分类断言保持原样。
