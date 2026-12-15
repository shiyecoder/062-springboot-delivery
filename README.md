# 外卖点餐与骑手配送系统

**项目编号** `062`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 062，外卖点餐与骑手配送系统」。具体材料以回复为准。

## 项目简介

写字楼商圈的外卖高峰集中在11点半到12点半，一个店铺十分钟能涌进二三十单，店员只能按接单顺序做，骑手到店后还要在门口干等。

派单目前靠调度员在群里喊，谁离得近、谁手上单少全凭记忆，超时之后商家说骑手慢、骑手说商家出餐慢，双方都拿不出时间节点。

本系统把店铺菜品维护、顾客下单支付、商家接单出餐、调度派单、骑手取送、超时异常和评价申诉串成一条时间线，用菜品制作时长、商家待做单量、骑手距离、天气标签算派单优先级，配送节点全部手工打点记录，不接地图路径规划和第三方运力平台。

#### 适用角色

- **下单顾客**　选店选菜、下单支付、查看出餐与配送节点、评价和申请售后。
- **站点调度员**　监控待派单池、手动改派、处理超时预警、统计骑手运力。
- 角色权限按“菜单权限 + 按钮权限 + 数据范围”三层控制：普通用户在门户只看到与本人相关的数据。
- 业务人员按本人或本部门范围查看，管理员按授权组织范围查看。前端隐藏按钮不等于授权，所有写接口必须后端复核。

#### 核心功能

提交订单时锁库存并生成待支付订单，15分钟内未支付自动取消，重复提交同一购物车只生成一单。

**商家接单与出餐**

新订单进入待接单并响铃提醒，商家3分钟内未接单推送调度员，超过10分钟自动取消并登记全额退款。接单时填写预计出餐时刻，系统按待做单量和菜品制作时长给出建议值，商家可上浮不超过10分钟。

**超时预警与异常处理**

距期望送达时间剩余10分钟且订单仍在配送中时进入超时预警列表，调度员可电话催单并记录。同一配送单只允许一个当前骑手，改派时校验原骑手是否已取餐，已取餐的改派需调度员二次确认。

业务字典（状态、类型、级别）写入 sys_dict_type 与 sys_dict_data，页面下拉统一从字典接口取。

**统计看板**

- **看板规则**　默认展示最近 30 天，可切换本月、本季度、本年和自定义日期。筛选条件刷新后保持。
- 图表点击后跳转到带对应筛选条件的列表，统计总数必须与明细总数一致。首页按 1440×900 一屏设计，不出现横向滚动。

暖橙外卖风格，商家工作台以时间轴和待办卡片为主，骑手端按钮大、字号大适配户外操作，后台沿用同一主色的数据台布局。

状态不能只靠颜色表达，必须同时显示中文标签或图标。图表颜色从主色、辅助色、强调色和中性灰派生，同一含义跨页面保持一致。

- **调度台**　左侧待派单池按优先级分排序，中间商圈分区展示骑手位置等级，右侧为改派与异常处理面板。

#### 业务流程与规则

**业务流程与状态机**

- **主流程**　待支付→待接单→制作中→待取餐→配送中→已送达。待接单→已取消。制作中→已取消。
- 状态流转统一由后端 transition 服务校验：先判断当前状态是否允许目标状态，再校验操作人、数据范围和必填原因。
- 最后在同一事务内更新业务表、写状态流水和站内消息。禁止前端直接提交 status 字段绕过流转。

#### 系统设计

**技术选型与运行环境**

- **数据库**　MySQL 8.0，库名 new_062，字符集 utf8mb4，排序规则 utf8mb4_general_ci。
- **文件存储**　本地磁盘 uploads/ 目录，按业务类型分目录，数据库只存相对路径。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/062/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 062」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
