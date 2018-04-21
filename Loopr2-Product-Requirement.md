
## 0420

by yl

- ❗️❗️刷新提示不够明显（建议：解锁后或者解锁前）
- ❗️❗️LRC 余额限制的提醒不友好：gateway base filter owner hold lrc less than 0
- ❗️LRC不足，提醒时提供购买链接
- ❗️价格输入容易输入为法币价格（右侧的币的提示，价格的提示）
- icon 缺失的 coin 的显示

by lwc

- ❗️❗️交易 tx 的流水，目前没有 order 逻辑，让用户很困惑 （方案已设计完成，待执行）
- ❗️Token详情的Weth不足让用户困惑。方案：告诉用户您当前的所有订单，需要xx数量的token，您缺少xxtoken的梳理，需要购买或者转换。
- 下单处 WETH = 0，能不能在旁边提供购买链接？
- 文案：你->您，的->地


by zkl

- ❗️所有的过滤筛选菜单，背景+placehold 样式让人以为不可点击
- 导航条，交易 菜单的激活状态不明显
- 英文状态下的 transaction no data

by community

- ❗️❗️撤单体验的优化：1、用户不知道查单要消耗 gas 2、撤单 gas 费用太高（避免撤单或者减少撤单gas）
- ❗️❗️用户对去中心化交易的交易成本 理解缺失
问题分析：
关于撤单消耗gas问题：用户是不理解去路印 去中心交易模式的 交易成本的优点和缺点 ，不理解 去中心交易的使用场景（不适合高频小额交易） 导致很难接收 撤单要扣gas(有时还很贵)




## 疑难杂症
- cloudfare 证书服务不稳定（目前找不到规律，表现的问题是：不用VPN无法打开loopr2）
- 部分情况下解锁时间等待时间过长问题 （keystore, metamask,ledger等）
- 证书缓存导致用户页面无法打开（目前本地无法复现这个问题）
- alb requset 带cookie，影响到 负载均衡


## 重点讨论
- ETH GAS 的体验设计
   - 时间速度优先 还是价格成本优先怎么展示给用户
    - 方法1：使用推荐值（价格高？交易速度快）
    - 方法2：使用系统设置值（可能快，可能高）
    - 方法3：自己滑动slide
    - 方法4：自己设置 price 和 limit
    - 是够告诉用户：帮你省了多少gas? 就好像 我们可以对比中心化交易所，这笔订单我帮你省了多少钱。
- LRC Fee 的体验设计
     - 可以不展示 percetage ，就像 eth gas的 时候，默认不会告诉用户 lrc Percetage，或者是默认隐藏 percetage，给用户一个入口让他能够知道。


## 优先级最高
- tx 不停的闪来闪去
- orders/trades init with market 
     - 选择market 切换当前市场的order的过滤条件（如果手动切换过市场后，就发现不会自动联动改变了）


## relay 优化
- token 相关：remove add custom toeken
- tx 相关：替我们解析好 extra data

## 关键体验
- 配置问题
   - fixed: token 配置+过滤
- 钱包相关优化
   - 转账：foo token 的 transfer 的 tx 的实时更新有问题（以太节点不稳定）
   - fixed：的 tx 的显示 和 tx 进度的显示（每次返回的空投结果都不一样）
   - 转账：transfer gas 的默认值优化，建议直接使用系统推荐值，并帮用户计算省了多少钱
   - 转账： gas fee的选择，老是点不中最佳推荐值
   - 空投：社区有用户无法空投绑定（待反馈），是否自动检测用户的eth余额，不够的话提醒用户
   - 空投：用户总是使用 demo 账号进行绑定空投
   - 空投：用户空投总想自定义 eth gas 
- tx相关问题
    - fixed: convert tx 有问题 
    - cancel order相关的tx目前是三种情况，显示的是否正确？
    - fills相关的tx目前是others ，显示几个？是否要去掉这些？
     - trade transactions ——等待relay优化完成
     - others icon
- tokens 相关问题
     - 用户账户上有什么token，就展示什么token
     -  取消当前的 add custom token 功能，将 add custom token 改为 favor token 
          - 否则会衍生出：我们不支持的custom token  和 relay 不支持的 custoken 不一致导致的问题
     - token的icons问题
     - 整个token的展示逻辑就都变了，faovr不需要，带个加好？
- trade 相关问题
     - advance trade page（深度和趋势图和行情）
    - palce order 的优化
- ticker相关问题
- Help system & document
   - faq
   - roadmap
    - feedback
    - 功能：支持版本，支持中英文，支持组件定制
     - 内容
             - 公测版的问题回答
             - 下单最多发多少个 tx,最少发最少个gas
            - 用户关心的时间：下单时间多久？成交下单多久？取消订单时间多久？与中心化交易所比怎么样
             - 用户关心的成本：下单多少成本，成交多少成本？取消订单多少成本？与中心化交易所比怎么样
             - 路印交易所：适合哪些用户玩：机构用户，公司用户，价值投资的用户
             - 路印交易所：适合哪些场景：大额来，小额走，低频价值投资来，高频短信操作走
             - 关键概念解释：WETH 
             - 关键概念的解释：LRC Fee 怎么翻译：交易费，手续费，用户会觉得是平台收的交易提成
             - ETH Gas ，gas越高速度越快。每次下单，发送的以太坊交易数量，每次成交，发送的以太坊数量 
- ringinfo
- transfer form 优化
    - fixed: gas limit 和 gas price 是 gas fee 的第三种设置模式，就像 ttl 一样
    - todo: data 怎么优化待定？
    - todo: 法币估值的交互 （tooltip or right）
    - fixed: transfer 取消

## BUG & ENHANCEMENT & FEATURE
- done: airdrop
    - 提醒airdrop 需要消费gas
    - 提醒如何获取 NEO address
- done: 白名单
- done：logo加上版本提示
- done: 账号加上账号类型（Demo,Metamask）
- done: 下单菜单中菜单数量过多，显示需要优化
- done：unlock wallet：时判断metamask未安装和锁定状态，直接在解锁按钮上提示用户
- fixed：修复视频背景全屏的bug
- fixed: ticker popover render
- fixed: balance socket render
- fixed：order locales bug
- fixed: portfolio 页面链接跳转
- fixed：未登录情况下，访问trade，返回home页
- fixed: ticker: 只有一个参考市场的时候（第一个和第二个的margin有问题）
- fixed: ticker: price formatter
- fixed: token popover render bug
- fixed: trend display red or green
- 路由：notfund

## 后续优化

- socket 相关
      - tradefrom, orderlist ,transaction list forceUpdate  when unlock
      - order cancel：监听 order cancel的tx的状态，tx success 之后 ，需要更新 order list （order状态）
      - old_weth: 监听 old_eth tx的状态，success 之后，需要 隐藏 那个old weth的提醒
      - 交易页 解锁钱包bug：由于目前 socket 是跟着页面走的，在页面的didamount 里面建立监听。所在在解锁之后，才拿到 wallet address ，所以没法建立监听（forceUpdate 也不行）
     - receive 需要在didAmount中获取 assets ，但是这时候socket不一定拿到assets了。


## 东哥反馈 0412
- 高：首页导航条变为白色，试一下light video 的效果
- 高：移动端页面 背景和设计
- 高：底部ticker的change的显示
- 低：导航条下拉圆角
- fixed: wallet 页面的主体内容的高度（自动占满屏幕的初值空间）


## 东哥反馈 0411
- fixed：首页视频背景
- fixed:   Home Wallet DEX 的显示和隐藏
- fixed:  字体太细
- fixed:  移动端 user-agent 判断，展示引导mobile设计的新页面

## 东哥反馈 0407
- fixed: 首页：滚动的行情字体没有层次，价格字体可以小点
- fixed：首页：滚动的行情的位置
- fixed:导航条：解锁后Home导航条应该隐藏掉
- 低：Settings: 未解锁钱包，trade tab 不予以显示
- 低：弹框：所有的弹出框 高度居中

## 团队意见
- 字体大小：placeholder 字体
- Notification Center: 用户某些消息可能没看清，给用户一个能够看到所有Notification的功能
- 按钮：部分按钮的大小是否过大？（设计师设计的比较大）
- slider：是否设置最小step 5或者10，帮助用户决策，减少点击时的误差
- Form：表单布局整体优化：placeOrder,Convert,Transfer
- Form：Convert Form 设置amount的输入框，左右布局和Convert页面非常不协调。但是整站是左右布局的
- Form：PlaceOrder 的布局，sell form 和 buy form 之间间距过大。
- Fonts：中文情况下，字体显示不友好
- fixed：Notification：error 和 success 颜色过于鲜艳
- relay input 长度 （内容显示不全，并且没有对齐）
- trading：各个设置选项，需要添加 tip 文案 
- 订单列表展示 expired time
- 左侧 token list的最大高度 和 右侧 tx的最大高度不一致
- token fm 目前是 toFixed ，自动四舍五入，不友好。应该是不四舍五入的保留小数位数

## 其他问题
- 配置从本地转移到Server：例如支持的tokens，目前都是本地，一旦调整，就要重新发布app


