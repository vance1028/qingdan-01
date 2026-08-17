# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

版本比对反了：qingdan versions 说 acme/httpx 现用 1.10.0、修复于 1.9.0，「现用是否已达修复」印的是「否」、判定「受影响」；而 acme/jsonx 现用 2.0.0、修复于 10.0.0，印的却是「是」、判定「已修复」。两条都反了，帮我修掉。

整条流水线里每一句「这个版本到没到修复版本」都从版本比较这一处过。现在的表现：

1. 1.10.0 与 1.9.0 相比得 1（认为 1.9.0 更大），应当得 -1；
2. 2.0.0 与 10.0.0 相比得 1（认为 2.0.0 更大），应当得 -1；
3. 1.0.9 与 1.0.10、0.9.0 与 0.10.0、9.0.0 与 10.0.0、3.9.1 与 3.10.0 全是同一个毛病：只要一边多一位数字，次序就翻过来；
4. 预发布也乱了：1.2.3-rc1 本该排在 1.2.3 底下，现在排在上面；
5. 排序跟着错：把 1.10.0 / 2.0.0 / 1.9.0 / 10.0.0 / 1.0.10 / 1.0.9 排一遍，得到 [1.0.10 1.0.9 1.10.0 1.9.0 10.0.0 2.0.0]，应当是 [1.0.9 1.0.10 1.9.0 1.10.0 2.0.0 10.0.0]；挑最高的挑出 1.9.0，应当是 1.10.0；
6. 落后档数跟着错：1.7.9 相对 1.12.0 算 0 档（应当 5 档），而已经越过修复点的 1.10.0 相对 1.9.0 算出 -1 档——负数；
7. 那些恰好不受影响的对子照旧对：1.0.0 < 1.2.0、2.11.0 < 2.11.4、4.0.2 < 4.0.3、0.14.7 < 0.15.0 都没问题，所以问题不是「一律反了」；
8. 次序本身还是自洽的：拿 28 个版本号两两互比，自反、反对称、可传递全都成立，两次排序结果也一致——错的不是一致性；
9. 版本号的解析没问题：1.10.0 读出来就是 1 / 10 / 0，写回来也是 1.10.0；
10. 连带的账面：qingdan overview 从「命中 5 条 已修复 2 条」变成「命中 4 条 已修复 3 条」，「按严重度 严重 2 高 1 中 1」变成「严重 1 高 2 中 1」，qingdan run 的「不合规 6 处」变成「3 处」；合规基线也被带塌：qingdan findings -bill clean 从「没有命中任何公告」变成报出一条；
11. 退出码一个都没动：run 仍以 5 退出，run -bill clean 仍以 0 退出，容器里 docker run <image> 的六条调用退出码与基线完全一致；
12. 命令行上 40 条调用里 17 条不同，其余 23 条一字不差——不问版本先后的那些板全对。

复现：拿现用 1.10.0 与修复版本 1.9.0 比一比，看「已达修复」答的是不是「是」。

期望行为：
- 版本次序按三段数字依次比较，每一段当数字比；
- 1.9.0 < 1.10.0、2.0.0 < 10.0.0、1.0.9 < 1.0.10、0.9.0 < 0.10.0、9.0.0 < 10.0.0、3.9.1 < 3.10.0 都要成立，正反两个方向都要成立；
- 带预发布标记的排在同样三个数字不带标记的下面；两个标记之间退回按标记的字面比；
- 「已达」与「低于」互为反面这条现有行为不许变；
- 落后档数不得为负；已经越过修复点的算 0 档；
- 次序仍要是一个全序：自反、反对称、可传递，且与给进去的次序无关；
- 那四对恰好同向的对子不许变；版本号的解析与写回不许变。

仓库里已有覆盖这个行为的测试。修完请保证 go test ./... 全绿。

## 含 Bug 版本

- 仓库：vance1028/qingdan-01
- 仓库地址：https://github.com/vance1028/qingdan-01.git
- parent SHA：49f6b792a6f76ae0969ac507652a4c5cec933535

## 复现步骤

```bash
git clone -- https://github.com/vance1028/qingdan-01.git bug-repro
cd bug-repro
git checkout --detach 49f6b792a6f76ae0969ac507652a4c5cec933535
go test ./internal/ver/ -run TestVersionOrder -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/ver/ -run TestVersionOrder -count=1 -v
=== RUN   TestVersionOrderIsByNumberNotByText
    order_behavior_test.go:32: 1.9.0 与 1.10.0 比得 1，应当是 -1（次段 9 小于 10，字面上 '9' 却大于 '1'）
--- FAIL: TestVersionOrderIsByNumberNotByText (0.00s)
=== RUN   TestVersionOrderAgreesWithTextWhereItHappensTo
--- PASS: TestVersionOrderAgreesWithTextWhereItHappensTo (0.00s)
=== RUN   TestVersionOrderDecidesTheTwoLibraryPairs
    order_behavior_test.go:88: 现用 1.10.0 已经越过修复版本 1.9.0，应当判为已达
--- FAIL: TestVersionOrderDecidesTheTwoLibraryPairs (0.00s)
=== RUN   TestVersionOrderKeepsPreReleaseBelowItsRelease
    order_behavior_test.go:122: 预发布 1.2.3-rc1 应当低于 1.2.3
--- FAIL: TestVersionOrderKeepsPreReleaseBelowItsRelease (0.00s)
=== RUN   TestVersionOrderIsATotalOrder
--- PASS: TestVersionOrderIsATotalOrder (0.00s)
=== RUN   TestVersionOrderSortsTheSameWhateverTheInputOrder
    order_behavior_test.go:185: 从第 1 个开始给进去，排出来是 [1.0.10 1.0.9 1.10.0 1.9.0 10.0.0 2.0.0]，应当是 [1.0.9 1.0.10 1.9.0 1.10.0 2.0.0 10.0.0]
--- FAIL: TestVersionOrderSortsTheSameWhateverTheInputOrder (0.00s)
FAIL
FAIL	qingdan/internal/ver	0.005s
FAIL

```

stderr：

```text
warning: internal/ver/order_behavior_test.go has type 100755, expected 100644
warning: internal/ver/order_behavior_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/ver/ -run TestVersionOrder -count=1 -v
=== RUN   TestVersionOrderIsByNumberNotByText
    order_behavior_test.go:32: 1.9.0 与 1.10.0 比得 1，应当是 -1（次段 9 小于 10，字面上 '9' 却大于 '1'）
--- FAIL: TestVersionOrderIsByNumberNotByText (0.00s)
=== RUN   TestVersionOrderAgreesWithTextWhereItHappensTo
--- PASS: TestVersionOrderAgreesWithTextWhereItHappensTo (0.00s)
=== RUN   TestVersionOrderDecidesTheTwoLibraryPairs
    order_behavior_test.go:88: 现用 1.10.0 已经越过修复版本 1.9.0，应当判为已达
--- FAIL: TestVersionOrderDecidesTheTwoLibraryPairs (0.00s)
=== RUN   TestVersionOrderKeepsPreReleaseBelowItsRelease
    order_behavior_test.go:122: 预发布 1.2.3-rc1 应当低于 1.2.3
--- FAIL: TestVersionOrderKeepsPreReleaseBelowItsRelease (0.00s)
=== RUN   TestVersionOrderIsATotalOrder
--- PASS: TestVersionOrderIsATotalOrder (0.05s)
=== RUN   TestVersionOrderSortsTheSameWhateverTheInputOrder
    order_behavior_test.go:185: 从第 1 个开始给进去，排出来是 [1.0.10 1.0.9 1.10.0 1.9.0 10.0.0 2.0.0]，应当是 [1.0.9 1.0.10 1.9.0 1.10.0 2.0.0 10.0.0]
--- FAIL: TestVersionOrderSortsTheSameWhateverTheInputOrder (0.00s)
FAIL
FAIL	qingdan/internal/ver	0.142s
FAIL

```

stderr：

```text
warning: internal/ver/order_behavior_test.go has type 100755, expected 100644
warning: internal/ver/order_behavior_test.go has type 100755, expected 100644

```

## 通过条件

通过标准：
1. 定向复现命令在修复后全部通过：go test ./internal/ver/ -run TestVersionOrder -count=1 -v
2. 全量回归通过：go test ./... -count=1（本仓库全量可跑，未做范围收敛）
3. gofmt -l . 无输出，go build ./...、go vet ./... 与 go test ./... 均通过
4. 仓库自带的 Dockerfile 仍可 docker build --target runtime 成功，并 docker run <image>、docker run <image> versions、docker run <image> run 的退出码保持 0 / 0 / 5
5. 断言的是公开行为：八对「按数字比与按字面比方向相反」的对子的双向比较、Less / AtLeast / Below 的一致性、预发布与其正式版的先后、内置目录两对决定性版本对的判定、28 个版本号的全序性质（自反、反对称、可传递）、任意输入次序下排序结果相同
6. 不得通过修改或跳过测试、放宽断言使结果变绿
7. 不得靠「把版本号补零成定长字符串再按字面比」绕过：同包用例断言的是三段数字的数值次序与预发布规则，补零式改法在预发布那一条上过不了（1.2.3-rc1 必须低于 1.2.3）
8. 不得把落后档数改成截断到 0 来掩盖第 6 条：同包用例同时断言 1.7.9 相对 1.12.0 是 5 档、2.0.0 相对 10.0.0 是 800 档，掩盖式改法过不了这两条
