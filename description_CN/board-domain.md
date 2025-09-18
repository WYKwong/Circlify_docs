[⬅ 返回 README](../README_CN.md)

## 板块领域设计（Board Domain Design）

### 实体（Entities）
- Board：板块元数据与启用的服务
- Membership：用户与板块的关系及其角色（`member`、`manager`、`owner`）
- JoinRequest：当启用 `approveJoin` 时产生的待审批加入记录
- AvailableService：全局可选功能目录（如 `approveJoin`）
- BoardServiceSetting：每板块、每服务实例的配置项（`SK` 使用 `serviceId`）；单例服务将 `serviceId = serviceType`
- BoardServicePermission：面向 Manager 的每服务权限
 - TradeItem：交易条目
 - TradeComment / TradeRating：交易评论与评分
 - Event：活动（单例服务下的实体）
 - EventAttendee：活动报名/候补关系

### 角色与授权（Roles and Authorization）
- Owner：完全控制；对所有服务动作隐式允许
- Manager：需在每服务上显式授予权限
- Member：基础参与；不具备管理操作

### 关键流程（Key Flows）
1) 创建板块（Board Creation）
   - Owner 以唯一的 `boardName` 创建，并选择 `enabledServices`
   - 创建者被加入为 `owner`
   - 可选的每服务设置保存在 `BoardServiceSettings`

2) 加入板块（Joining a Board）
   - 若未启用 `approveJoin` → 直接加入为 `member`
   - 若启用 → 创建一条 `JoinRequest`；若开启 `askQuestion` 且设置了 `questionText`，则必须填写答案

3) 审批（Approvals）
   - Owner 审阅 `JoinRequest`
   - 通过 → 创建成员关系并删除请求
   - 拒绝 → 删除请求

4) 管理者权限（Manager Permissions）
   - Owner 为 Manager 授予或撤销特定服务的权限（例如 `approveJoin`），存储在 `BoardServicePermissions`
   - 前端通过 `GET /boards/:id/services/:serviceType/permissions/me` 自检并切换功能

5) 前端展示与路由（约定）
- 板块详情页 `boards/[id]` 的 “Enabled Services” 区域仅依据 `Boards.enabledServices` 显示服务名。
- 对多实例服务（如 `trades`），点击服务名跳转到 `boards/[id]/trades` 页面，在该页面顶部以 Tab 显示所有实例名称，按 `sortOrder` 升序排列，切换 Tab 查看对应实例内容。

6) 活动（Events）流程概览
- 创建/发布：Owner 或授权管理员创建活动（标题、时间、容量、封面），发布后开放报名窗口。
- 报名/取消：成员在报名窗口内进行报名或取消；超额时进入候补队列。
- 候补转正：当有名额释放或容量提升时，由系统任务（EventBridge + Lambda）按报名时间将候补转为 confirmed。
- 结束/归档：活动结束后状态置为 ended；可在板块活动列表查看历史活动与报名统计。


