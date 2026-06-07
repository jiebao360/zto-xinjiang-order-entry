---
name: "zto-xinjiang-order-entry"
description: "中通新疆批发录单状态机"
status: proposal
version: "v2"
date: "2026-06-07T10:53:42.804Z"
---

# ZTO Xinjiang Order Entry

把中通快运录单页当成一个**脆弱状态机**处理，不把它当普通网页表单处理。

## 何时使用

当用户出现以下需求时使用本 Skill：

- 用户说「中通快运录单」「开单」「保存」「下一单」
- 用户指定寄件客户是「新疆批发」
- 用户希望用浏览器自动化在已登录页面录单
- 用户强调 Google Chrome for Testing、browser、agent-browser、CDP

典型触发语句：

- 「用中通录单技能帮我开一单新疆批发」
- 「在 Chrome for Testing 里录入这单新疆批发」
- 「新疆批发，手机号，地址，包装类型，重量」

## 核心原则

1. **低自由度执行**：一次只处理一个字段，不连续批量灌值。
2. **每一步提交并观察**：每填一个字段，都要按 Enter/Tab 或选择候选项，并读取页面状态确认。
3. **下拉框必须真实选择**：看到文字不代表系统已接受，必须检查隐藏值或组件 value。
4. **失败只修复被点名字段**：字段值回填失败、被清空、或保存时报必填错误，就回到该字段重做，不要整单重做。
5. **保存前必须确认三件事**：目的网点、物品类型、包装类型已被系统接受。
6. **不要盲点复选框**：电子主单录单只在未勾选时点击，已勾选时不要再点。
7. **绝对不要勾选易碎品**：易碎品应保持未勾选；保存前必须检查，若被勾选要先取消。

## 默认模板：新疆批发

| 字段 | 默认/规则 |
|---|---|
| 寄件人 | 新疆批发 |
| 寄件人选择方式 | 输入「新疆批发」→ 点击第一条候选 → 等页面自动刷新 |
| 寄件人选中判定 | 寄件手机自动带出且不为空 |
| 收件人姓名 | 默认填收件手机号 |
| 收件手机 | 只填手机号，不混入地址 |
| 物品名称 | 食品 |
| 物品类型 | 加工食品/饮料 |
| 物品声明价值 | 500 |
| 件数 | 默认 1 |
| 包装类型 | 用户提供 |
| 易碎品 | 必须保持未勾选 |
| 体积 | weight_kg × 0.005，保留 3 位小数 |

包装规则：

- 用户说「桶」：填「桶」，不要写成「纸箱桶」。
- 用户说「胶纸」：走胶纸专用流程，不要直接假设下拉框里有「胶纸」。
- 用户说「胶纸桶」：按用户原词输入，除非用户明确要求只填「桶」。

## 输入数据模型

```json
{
  "sender_alias": "新疆批发",
  "recipient_phone": "19146523813",
  "recipient_address": "上海市上海市宝山区大场镇真大路329号新疆烧烤",
  "pieces": 1,
  "weight_kg": 18,
  "volume_m3": 0.09,
  "goods_name": "食品",
  "goods_type": "加工食品/饮料",
  "package_type": "胶纸",
  "fragile": false,
  "declared_value": 500
}
```

`volume_m3` 默认保留 3 位小数；如系统自动计算，以系统值为准。`fragile` 固定为 `false`，不要勾选易碎品。

## 浏览器接管

优先使用已登录的 Chrome for Testing / Chrome 会话。

1. 优先用 agent-browser 或等价 CDP 工具接管当前标签页。
2. 若已有登录态，不重新走账号登录流程。
3. 若普通 Chrome 无法被接管，可启动独立 CDP 会话：

```bash
open -na "Google Chrome" --args \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/.openclaw/browser-profiles/zto-cdp" \
  --no-first-run \
  --no-default-browser-check \
  "https://ws.zto56.com/module/index?mv=index"
```

4. 用 CDP 接管：

```bash
agent-browser --cdp 9222 snapshot -i
```

如果左侧菜单已出现「网点录单」，进入「新网点录单」。也可在系统生成的 iframe URL 中直接打开 `operation/sino_ewb_input_new` 页面。

## 标准录单流程

### Step 0：确认页面状态

确认：

- 页面已处于中通快运录单页 / 新网点录单页。
- 当前不是「上一单仍在保存中」状态。
- 若「保存」按钮灰色，同时打印按钮可用，通常表示上一单已成功，可点「新增」进入下一单。

### Step 1：确认电子主单录单

检查 `dzMainInput` / `input[name="dzMainInput"]` 是否已勾选。

- 仅当 `checked=false` 时点击一次。
- 不要为了保险再点第二次。
- 勾选后运单号通常会自动带出。

检查脚本：

```javascript
(() => {
  const input = document.querySelector('input[name="dzMainInput"]') || document.getElementById('mini-58$check');
  return { checked: input?.checked, ewbNo: document.getElementById('ewbNo$text')?.value };
})()
```

### Step 2：选择寄件人

1. 聚焦寄件人输入框。
2. 输入「新疆批发」。
3. 点击第一条候选项，或按系统候选方式确认。
4. 等待页面自动刷新。
5. 检查寄件手机是否自动带出且非空。

刷新完成判定：

```javascript
(() => ({
  sender: document.getElementById('txtSendMan$text')?.value,
  phone: document.getElementById('sendPhone$text')?.value,
  company: document.getElementById('sendCompany$text')?.value,
  address: document.getElementById('sendAddress$text')?.value
}))()
```

如果寄件手机没带出，说明寄件人没有真正选中，必须重做本步骤。

### Step 3：逐字段填写收件信息

收件区最容易丢值，必须按顺序走：

1. 收件人：输入手机号，提交。
2. 收件手机：输入同一个手机号。
3. 从收件手机开始，按 Tab 两次，进入收件地址。
4. 收件地址：输入完整地址。
5. 地址输入完成后，触发线路识别。

常用字段：

| 字段 | DOM ID |
|---|---|
| 收件人 | `txtReceiveMan$text` |
| 收件手机 | `receivePhoneSms$text` |
| 收件地址 | `receiveAddress$text` |
| 目的网点 | `receiveDest$text` / `receiveDest$value` |
| 二级网点 | `secondReceiveDest$text` |
| 目的分拨中心 | `receiveCenter$text` |
| 派送说明 | `deliveryDeclare$text` |
| 地址派送方式 | `addressDelivery$text` |

地址触发主路径：

1. 地址输入完成。
2. 确认焦点仍停留在「收件地址」输入框。
3. 直接按 Enter。
4. 等待 0.8-1.5 秒，观察是否自动联动。
5. 若目的网点仍为空：鼠标点击收件地址输入框内部，再按一次 Enter。
6. 若仍未联动：点击目的网点区域作为兜底触发。
7. 若还未联动，再点击「地址解析」。

不要把这些动作当主路径：地址输完立刻点目的网点、一上来点地址解析、一上来开智能填写。

地址步骤完成判定：出现省市区镇、目的网点、二级网点、目的分拨中心、派送说明中的任一有效联动。

推荐检查：

```javascript
(() => ({
  recipient: document.getElementById('txtReceiveMan$text')?.value,
  phone: document.getElementById('receivePhoneSms$text')?.value,
  address: document.getElementById('receiveAddress$text')?.value,
  province: document.getElementById('receiveProvince$text')?.value,
  city: document.getElementById('receiveCity$text')?.value,
  county: document.getElementById('receiveCounty$text')?.value,
  town: document.getElementById('receiveTown$text')?.value,
  dest: document.getElementById('receiveDest$text')?.value,
  destValue: document.getElementById('receiveDest$value')?.value,
  secondDest: document.getElementById('secondReceiveDest$text')?.value,
  center: document.getElementById('receiveCenter$text')?.value,
  deliveryDeclare: document.getElementById('deliveryDeclare$text')?.value,
  addressDelivery: document.getElementById('addressDelivery$text')?.value
}))()
```

若这些字段都没有联动，不进入保存阶段。

### Step 4：逐字段填写货物信息

字段顺序：物品名称 → 物品类型 → 包装类型 → 确认易碎品未勾选 → 件数 → 重量 → 体积 → 物品声明价值。

| 字段 | DOM ID / 规则 |
|---|---|
| 物品名称 | `txtGoodsType$text` |
| 物品类型文本 | `cbxWareType$text` |
| 物品类型隐藏值 | `cbxWareType$value` |
| 包装类型文本 | `txtWrapType$text` |
| 包装类型隐藏值 | `txtWrapType$value` |
| 易碎品 | 必须未勾选；不要点击勾选 |
| 实际重量 | `dobActualWeight$text` |
| 体积 | `dobVolume$text` |
| 结算重量 | `dobSettleWeight$text` |
| 总件数 | `inbPiece$text` |
| 物品声明价值 | `dobInsuredAmount$text` |

#### 物品名称

默认输入「食品」。输入 → Enter → 读取 `txtGoodsType$text` 确认值为「食品」。

#### 物品类型

不能只输入文字。已验证候选：`wareTypeId=4`，`wareTypeName=加工食品/饮料`。

可用 MiniUI 组件 API 真实选择：

```javascript
(() => {
  const comp = mini.get('cbxWareType');
  comp.setValue('4');
  comp.setText('加工食品/饮料');
  try { comp.doValueChanged && comp.doValueChanged(); } catch(e) {}
  try { comp.fire && comp.fire('valuechanged'); } catch(e) {}
  return {
    text: comp.getText(),
    value: comp.getValue(),
    domText: document.getElementById('cbxWareType$text')?.value,
    domVal: document.getElementById('cbxWareType$value')?.value
  };
})()
```

成功判定：`cbxWareType$text=加工食品/饮料` 且 `cbxWareType$value=4`。

保存时如果报「物品类型请选择类别」，说明只是显示文字，没有真正选中，必须重做。

#### 包装类型

包装类型必须系统接受。

「胶纸」专用流程：

1. 先打开包装类型下拉框。
2. 先选择「纸箱」。
3. 再回到包装类型输入框。
4. 把显示值从「纸箱」改成「胶纸」。
5. 提交后再继续。

已验证包装候选中「纸箱」为：`dictId=3085`，`dictName=纸箱`。

可用 MiniUI API：

```javascript
(() => {
  const comp = mini.get('txtWrapType');
  comp.setValue('3085');
  comp.setText('纸箱');
  try { comp.doValueChanged && comp.doValueChanged(); } catch(e) {}
  try { comp.fire && comp.fire('valuechanged'); } catch(e) {}
  return {
    text: comp.getText(),
    value: comp.getValue(),
    domText: document.getElementById('txtWrapType$text')?.value,
    domVal: document.getElementById('txtWrapType$value')?.value
  };
})()
```

然后将 `txtWrapType$text` 改成「胶纸」，按 Enter 提交。

成功判定：`txtWrapType$text=胶纸` 且 `txtWrapType$value=胶纸`。

如果保存时报「包装类型不能为空」，按胶纸专用流程重做。

#### 易碎品

**不要勾选易碎品。**

执行要求：

1. 不主动点击易碎品复选框。
2. 货物信息填写后、保存前，检查易碎品是否未勾选。
3. 如果发现易碎品已勾选，先取消勾选，再继续保存。
4. 不要把「桶」「胶纸」「胶纸桶」理解为易碎品。

建议通过包含「易碎品」文本的邻近 checkbox 定位；找不到时不要盲点，只在可确认字段时处理。

#### 件数、重量、体积、声明价值

- 件数默认 1。
- 重量输入公斤数，提交后观察 `dobActualWeight$text` 与 `dobSettleWeight$text`。
- 体积 = 重量 kg × 0.005。18kg → 0.090，31kg → 0.155，系统可能显示 `0.1550`。
- 声明价值固定 500，输入后必须按 Tab 提交，成功显示 `500.00`。

## 保存前检查

保存前至少确认：

- 电子主单录单已勾选。
- 运单号已带出。
- 寄件人已选中，寄件手机非空。
- 收件人与收件手机已填。
- 收件地址已触发线路识别。
- 目的网点有值。
- 物品名称已生效。
- 物品类型真实选择：`cbxWareType$value=4`。
- 包装类型真实接受：胶纸场景 `txtWrapType$text=胶纸` 且 `txtWrapType$value=胶纸`；桶场景 `txtWrapType$text=桶` 且 `txtWrapType$value=桶`。
- 易碎品未勾选。
- 物品声明价值已通过 Tab 提交。

推荐检查：

```javascript
(() => {
  const ids = [
    'ewbNo$text',
    'txtSendMan$text','sendPhone$text',
    'txtReceiveMan$text','receivePhoneSms$text','receiveAddress$text',
    'receiveDest$text','secondReceiveDest$text','receiveCenter$text',
    'txtGoodsType$text','cbxWareType$text','cbxWareType$value',
    'txtWrapType$text','txtWrapType$value',
    'dobActualWeight$text','dobVolume$text','inbPiece$text','dobInsuredAmount$text',
    'lblCostTotalCount1$text'
  ];
  return Object.fromEntries(ids.map(id => [id, document.getElementById(id)?.value]));
})()
```

易碎品检查：如果能可靠定位易碎品 checkbox，确认其 `checked=false`；如果无法定位，不要盲点。

## 保存策略

1. 先确认电子主单录单已勾选、运单号已带出。
2. 保存前确认关键字段，并确认易碎品未勾选。
3. 点击「保存」。
4. 等待 5-8 秒。
5. 读取按钮状态与提示。

如果第一次保存只触发成本计算，未出现成功态，也未报错：

- 不连续狂点。
- 检查电子主单录单是否勾选。
- 检查运单号是否带出。
- 检查总计是否已计算。
- 检查易碎品未勾选。
- 再保存一次。

## 成功判定

满足以下任意组合时，判定为开单成功：

- 出现提示：数据保存成功。
- 保存按钮变灰或不可点。
- 运单号保留且字段变为 disabled。
- 打印主单、打印子单、打印回单、一键打印按钮可用。

实测成功状态：

```json
{
  "savebtn": { "disabled": true, "text": "保存" },
  "printEwbbtn": { "disabled": false, "text": "打印主单" },
  "printHewbbtn": { "disabled": false, "text": "打印子单" },
  "printRewbbtn": { "disabled": false, "text": "打印回单" },
  "oneKeyPrintBtn": { "disabled": false, "text": "一键打印" }
}
```

## 成本信息记录

读取「成本信息」区域的「总计」。

| 成本项 | DOM ID |
|---|---|
| 运输费 | `transportation$text` |
| 区域平衡费 | `balancedRegionAmount$text` |
| 服务保障费 | `dobPremium1$text` |
| 其它 | `dobOtherFee1$text` |
| 面单费 | `faceNoFee$text` |
| 总计 | `lblCostTotalCount1$text` |

如果未能读取到费用，说明：单已保存，但本次未成功抓到总计运费。

## 失败重试规则

若保存时报错，只修复被点名字段，然后再次保存，不要整单重做。

| 报错 | 对应动作 |
|---|---|
| 手机和电话必须填写一个 | 回到收件手机，重新输入手机号并提交 |
| 手机手机号没有 | 回到收件手机，只填手机号，不要混入地址 |
| 物品名称不能为空 | 回到物品名称，重新输入并提交 |
| 物品类型请选择类别 | 重新打开物品类型下拉框，用候选项真实选择「加工食品/饮料」 |
| 包装类型不能为空 | 若包装类型是胶纸，执行胶纸专用修复；否则按普通包装类型流程重做 |
| 易碎品被勾选 | 取消易碎品勾选后再保存 |
| 保存后无成功态也无报错 | 检查电子主单录单是否勾选、运单号是否带出、易碎品未勾选；若电子主单未勾选，只点一次后再保存 |

## 输出要求

完成一次录单后，输出：

```text
开单结果：成功/失败
寄件客户：新疆批发
运单号：<运单号或未读取到>
收件手机：<手机号>
收件地址：<地址>
件数：<件数>
重量：<kg>
体积：<m³>
包装类型：<包装>
易碎品：未勾选
物品名称：<名称>
物品类型：加工食品/饮料
声明价值：500
目的网点：<目的网点>
二级网点：<二级网点或空>
目的分拨中心：<分拨中心或空>
总计运费：<金额或未读取到>
```

## 已验证示例

### 2026-06-07 实测成功 1

输入：

```json
{
  "sender_alias": "新疆批发",
  "recipient_phone": "18197844075",
  "recipient_address": "江西省赣州市章贡区潭口镇青衫路65号",
  "pieces": 1,
  "weight_kg": 18,
  "volume_m3": 0.09,
  "goods_name": "食品",
  "goods_type": "加工食品/饮料",
  "package_type": "胶纸",
  "fragile": false,
  "declared_value": 500
}
```

结果：

```text
运单号：800202300252
目的网点：赣州沙石
二级网点：赣州潭东潭口
目的分拨中心：赣州分拨中心
总计：11.93
```

### 2026-06-07 实测成功 2

输入：

```json
{
  "sender_alias": "新疆批发",
  "recipient_phone": "18016930383",
  "recipient_address": "广东省广州市从化区青云路荔枝花园麦麦提艾力",
  "pieces": 1,
  "weight_kg": 31,
  "volume_m3": 0.155,
  "goods_name": "食品",
  "goods_type": "加工食品/饮料",
  "package_type": "桶",
  "fragile": false,
  "declared_value": 500
}
```

结果：

```text
运单号：800202301421
目的网点：广州白云从化
二级网点：空
目的分拨中心：白云分拨中心
总计：21.05
```

成功判定：保存后保存按钮变灰不可点，打印主单/打印子单/打印回单/一键打印按钮可用。

## 关键提醒

- 不要勾选易碎品。
- 不要一次性把所有字段都 fill 完再保存。
- 不要把地址写进手机号字段。
- 不要假设下拉框里的显示值已经被系统接收。
- 不要在电子主单录单已勾选时再次点击。
- 只要页面给出明确报错，就按报错字段回修，减少额外扰动。