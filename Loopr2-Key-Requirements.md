
# Key Requirements

- 整站 ETH GAS 设置的体验
- LRC Fee 的设置体验（弱化设置，强化推荐）
- Help Documnet + Feedback
- Sockets性能和结架构优化
- Transaction 模块优化

## 其他疑难杂症
- cloudfare 证书服务不稳定（目前找不到规律，表现的问题是：不用VPN无法打开loopr2）
- 部分情况下解锁时间等待时间过长问题 （keystore, metamask,ledger等）
- 证书缓存导致用户页面无法打开（目前本地无法复现这个问题）

## GAS 体验设计
ETH GAS 的体验设计
- 时间速度优先 还是价格成本优先怎么展示给用户
- 方法1：使用推荐值（价格高？交易速度快）
- 方法2：使用系统设置值（可能快，可能高）
- 方法3：自己滑动slide
- 方法4：自己设置 price 和 limit
- 是否告诉用户：帮你省了多少gas? 就好像 我们对比传统交易所，这笔订单我帮你省了多少钱。
LRC GAS 的体验设计
- 可以不展示 percetage ，就像 eth gas的 时候，默认不会告诉用户lrc Percetage，
- 是默认隐藏 percetage，给用户一个入口让他能够知道。

## socket性能和架构优化

- tradefrom, orderlist ,transaction list forceUpdate  when unlock
- order cancel：监听 order cancel的tx的状态，tx success 之后 ，需要更新 order list （order状态）
- old_weth: 监听 old_eth tx的状态，success 之后，需要 隐藏 那个old weth的提醒
- 交易页 解锁钱包bug：由于目前 socket 是跟着页面走的，在页面的didamount 里面建立监听。所在在解锁之后，才拿到 wallet address ，所以没法建立监听（forceUpdate 也不行）
- receive 需要在didAmount中获取 assets ，但是这时候socket不一定拿到assets了。


## Help document & Feedback

- 下单最多发多少个 tx,最少发最少个gas
- 用户关心的时间：下单时间多久？成交下单多久？取消订单时间多久？与中心化交易所比怎么样
- 用户关心的成本：下单多少成本，成交多少成本？取消订单多少成本？与中心化交易所比怎么样
- 路印交易所：适合哪些用户玩：机构用户，公司用户，价值投资的用户
- 路印交易所：适合哪些场景：大额来，小额走，低频价值投资来，高频短信操作走
- 关键概念解释：WETH 
- 关键概念的解释：LRC Fee 怎么翻译：交易费，手续费，用户会觉得是平台收的交易提成
- ETH Gas ，gas越高速度越快。每次下单，发送的以太坊交易数量，每次成交，发送的以太坊数量




