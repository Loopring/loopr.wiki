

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


## 后续优化

- socket 相关
      - tradefrom, orderlist ,transaction list forceUpdate  when unlock
      - order cancel：监听 order cancel的tx的状态，tx success 之后 ，需要更新 order list （order状态）
      - old_weth: 监听 old_eth tx的状态，success 之后，需要 隐藏 那个old weth的提醒
      - 交易页 解锁钱包bug：由于目前 socket 是跟着页面走的，在页面的didamount 里面建立监听。所在在解锁之后，才拿到 wallet address ，所以没法建立监听（forceUpdate 也不行）
     - receive 需要在didAmount中获取 assets ，但是这时候socket不一定拿到assets了。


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