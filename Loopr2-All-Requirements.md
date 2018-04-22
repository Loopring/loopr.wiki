# Requirements from frontend

#### Airdrop
- ⭐️⭐️用户自定义空投 eth gas —— 整站 GAS 体验的优化
- ⭐️是否自动检测用户的eth余额，不够的话提醒用户
- 🐞🐞每次返回的空投结果都不一样(负载均衡和request cookie)
- ✅用户总是使用 demo 账号进行绑定空投（给予提示请使用其他方式解锁账号）
- ✅ux 优化（1、去除类型 2、增加 ETH 地址展示 3、优化表单布局 4、文案优化 5、提示用户如何获取 NEO 和QTUM 地址等 ）

#### Token
- ⭐️⭐️⭐️用户address上有什么token，就展示什么token,无需 add custome token 功能
- 如果remove add custom token之后，token的展示逻辑就都变了，faovr是否需要，替换为+号？
- ✅增加token的默认排序（部分置顶其他按照balance数量）

#### Transaction
- 🐞🐞🐞pending tx 有一定可能性会丢失
- 🐞🐞🐞tx 不间歇性出现会不停的页面刷新闪动情况（好像是多个 socket 连接引起的）
- ⭐️⭐️⭐️展示用户的空投等其他相关的 tx ，解决方案：不做新的分类，通过解析 extra data 对 空投 tx 做不同展示
- ⭐️⭐️⭐️Order相关的tx逻辑分散，不清楚：解决方案：全部合并为一个order类型的tx,一个tx展示所有相关token资产收入和支出
- cancel tx icon 展示让人误解，以为是能点击x号
- others tx icon 能否更清楚些（目前是coin）
- cancel order相关的tx目前是三种情况，显示的是否正确？
- ✅⭐️tx的时间太长（三个快确认，变为1个块确认）
- ✅🐞convert tx 展示有问题 
- ✅tx 基础优化 （enable tx icon）

#### Transfer
- 🐞🐞速度很快的切换token transfer form 的 token 会出错
- ⭐️⭐️⭐️transfer gas 的默认值优化，建议直接使用系统推荐值，并帮用户计算省了多少钱
- ✅gas fee 字段 的UX优化（三种模式递进的UX:text->slide->input）
- ✅gas fee 加上法币估值
- ✅transfer cancel 优化：cancel = 返回 上一页，不直接关闭

#### PalceOrder
- pirce input 显示法币金额
- ampunt input 显示最大金额
- ⭐️⭐️⭐️LRC GAS的设置体验的继续优化
- ✅增加 LRC GAS,Total字段的法币显示

#### Orders & Fills
- 🐞 Orders 的 filter 跟随market的联动（如果手动切换过过滤条件后，就发现不会自动联动改变了）
- 🐞Market Fills 的 filter 跟随 market 联动
- 🐞Wallet Fills 和 Market fills 不关联联动

#### Wallet
- ⭐️metamask connect 时间有时过长，体验需优化
- ⭐️keystore unlock 时间有时很长，体验优化（privatekey 解析后置？）
- ✅优化钱包备份页面：增加进入钱包的导航交互
- ✅优化DemoWallet的提醒
- ✅优化突出wallet 类型的展示
- ✅Unlock by Metamask  UX流程 和 UI 优化
- ✅白名单
- ✅Beta版交易限额设置

#### Tikcer
- ✅优化ui：table 色彩层次
- ✅优化ux：整行可点击切换市场
- ✅🐞解决 popover render bug
- ✅增加 ticker trend component 控制行情红色绿色变化

#### 基础服务
- ⭐️⭐️⭐️整站GAS解决方案（详情查看 Loopr2 PKR ）
- ⭐️⭐️⭐️ Sockets架构优化（详情查看 Loopr2 PKR ）
- ✅配置层 token 配置+过滤

#### others
- ⭐️⭐️⭐️Help Document （详情查看 Loopr2 PKR ）
- ⭐️⭐️⭐️奇怪的问题 （详情查看 Loopr2 PKR ）
- ⭐️⭐️⭐️Notification Center: 用户某些消息可能没看清，给用户一个查看所有提醒的功能
- ✅logo加上版本提示
- ✅账号加上账号类型（Demo,Metamask）
- ✅下单菜单中菜单数量过多，显示需要优化
- ✅unlock wallet：时判断metamask未安装和锁定状态，直接在解锁按钮上提示用户
- ✅修复视频背景并非全屏的bug
- ✅ticker popover render
- ✅balance socket render
- ✅order locales bug
- ✅portfolio 页面链接跳转
- ✅未登录情况下，访问trade，返回home页
- ✅ticker: 只有一个参考市场的时候（第一个和第二个的margin有问题）
- ✅ticker: price formatter
- ✅token popover render bug
- ✅trend display red or green
- ✅按钮：部分按钮的大小是否过大？（设计师设计的比较大）
- ✅Form：PlaceOrder 的布局，sell form 和 buy form 之间间距过大。
- ✅Notification：error 和 success 颜色过于鲜艳
- ✅左侧 token list的最大高度 和 右侧 tx的最大高度不一致
- ❗️❗️Form：表单布局整体优化：placeOrder,Convert,Transfer
- ❗️❗Convert: amount input layout 非常不协调,但是整站是左右布局的
- ❗️❗️token fm 目前是 toFixed ，自动四舍五入，不友好。应该是不四舍五入的保留小数位数
- ❗️notfund路由
- ❗️exception Page 501 502,404
- slider：是否设置最小step 5或者10，帮助用户决策，减少点击时的误差
- 字体大小：placeholder 字体和整体不一致
- Fonts：中文情况下，字体显示不友好
- setting relay input 长度 （内容显示不全，并且没有对齐）
- setting trading：各个设置选项，需要添加 tip 文案 
- 订单列表展示 expired time
- 配置从本地转移到Server：例如支持的tokens，目前都是本地，一旦调整，就要重新发布app
- advance trade page (orderbook,trend)
- ringinfo
- socket 断开或者长久没连接时的提醒？


# Requirements From Other Sources

#### 0420 feedbacks

by community
- ⭐️⭐️撤单体验的优化：1、用户不知道查单要消耗 gas 2、撤单 gas 费用太高（避免撤单或者减少撤单gas）
- ⭐️⭐️用户对去中心化交易的交易成本 理解缺失
- ⭐️⭐️⭐️等待过程中刷新，需要重新解锁，输入密码，整个流程太麻烦了
问题分析：
关于撤单消耗gas问题：用户是不理解去路印 去中心交易模式的 交易成本的优点和缺点 ，不理解 去中心交易的使用场景（不适合高频小额交易） 导致很难接收 撤单要扣gas(有时还很贵)


by yl
- ⭐️⭐️刷新提示不够明显（建议：解锁后或者解锁前）
- ⭐️⭐️LRC 余额限制的提醒不友好：gateway base filter owner hold lrc less than 0
- ⭐️LRC不足，提醒时提供购买链接
- ⭐️价格输入容易输入为法币价格（右侧的币的提示，价格的提示）
- ✅icon 缺失的 coin 的显示

by lwc

- ⭐️⭐️交易 tx 的流水，目前没有 order 逻辑，让用户很困惑 （方案已设计完成，待执行）
- ⭐️⭐️Token详情的Weth不足让用户困惑。方案：告诉用户您当前的所有订单，需要xx数量的token，您缺少xxtoken的梳理，需要购买或者转换。
- 下单处 WETH = 0，能不能在旁边提供购买链接？
- ✅文案：你->您，的->地

by zkl
- ✅下单表单 total 部分的信息需要强化（间距和字体颜色）
- ⭐️所有的过滤筛选菜单，背景+placeholder 样式让人以为不可点击
- ✅英文状态下的 transaction no data
- 导航条，交易 菜单的激活状态不明显



by wallet
- ⭐️⭐️⭐️yjmd (UI & UX)
- ⭐️⭐️⭐️smcd (UI & UX)
- ✅metamask步骤优化：refresh 按钮的位置优化

#### 东哥反馈 0412

- 首页导航条变为白色，试一下light video 的效果
- 导航条下拉圆角
- ✅移动端页面 背景和设计
- ✅底部ticker的change的显示
- ✅wallet 页面的主体内容的高度（自动占满屏幕的初值空间）

#### 东哥反馈 0411
- ✅首页视频背景
- ✅Home Wallet DEX 的显示和隐藏
- ✅字体太细
- ✅移动端 user-agent 判断，展示引导mobile设计的新页面

#### 东哥反馈 0407
- ✅首页：滚动的行情字体没有层次，价格字体可以小点
- ✅首页：滚动的行情的位置
- ✅导航条：解锁后Home导航条应该隐藏掉
- Settings: 未解锁钱包，trade tab 不予以显示
- 弹框：所有的弹出框 高度居中

