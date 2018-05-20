
## Circulr Todolist

- Modules
  - Storage，Config，Locales
- Containers
  - Gas Form Container
- 其他
  - animation (先都使用modals吧)
  - HTTP 请求 无法连接或者连接超时？
  - scroll bar

  
## May Week4 0521~0527

侯宗保
- 核心动画的完成（Panel+Animation）
- Review PlaceOrder Page & Formatter (FormContainer)
- locales的架构

## May Week3 0514~05120

#### Circulr

- 侯宗保 
  - ✅初步完成 tokenList，ordersList,fillList,ringDetail,txList,txDetail,tickersList
  - ✅初步完成 tokensFm，tokenFm,orderFm,OrdersFm,txFm,fillFm,ringFm,tickersFm
  - ✅初步完成 上述页面的串联和关联


#### loopr
- bug
  - ✅[bug][convert]顺序出错
  - [cancelOrder]
  - [object.assign]
  - ticker_req store 没及时更新问题
- 优化
  - [placeOrder]下单价格很高要提示用户
  - [token]icon
  - [token]number display (正常余额，usd,cny法币估值)
  - [markets][orders][orderbook][sockets]
  - [markets][tradeshistory]
  - [markets][placeOrder]
  - [gas][gasContianer][gasComponent]
  - [scoket][balance][loading]




## May Week2 0507~05113

#### Circulr

- 侯宗保
  - ✅支持书鸿：完成Components & Routes & Layout 架构
  - ✅支持永丰和亚东：完成modules的业务框架，开始 form 和 formatter 业务功能的实现
  - ✅Socket优化：SocketContainer
  - ✅抽离Loopr2中可复用的container和Component
  - 支持永丰和亚东：FormContianer
- 书鸿
  - 将 Html 添加到到 React Component 中
  - 表单组件优化完成
  - 优化UI细节
- 永丰+亚东
  - TxFormatter
  - OrderFormatter
  - TokenFormatter
  - Transfer form
  - Convert form
  - Placer Order form

#### Loopr2

- ✅[fills] rewardLRC 数据位数bug
- ✅[unlock][助记词] UX
- ✅[tx][gas]显示tx的gas，如果交易的gas显示，是由矿工支付gas
- ✅[tx]order tx













