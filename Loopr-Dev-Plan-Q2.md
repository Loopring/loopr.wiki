
## Circulr Todolist

- Modules
  - Storage，Config，Locales
- Formatters
  - tokens/token formatter
  - order/orders formatter
  - tx/txs formatter
  - ticker/tickers formatter
  - common formatter:  Price,Amount,Total等
- Models
  - Sockets Models
  - RPC Models
  - Token Models
- Containers
  - Gas Form Container
- 其他
  - animation (先都使用modals吧)
  - HTTP 请求 无法连接或者连接超时？
  - contianer 嵌套ID 和 alias
  - scroll bar

  


## May Week3 0514~05120

#### Circulr

- 侯宗保 
  - 协助永丰完成 formWrapper 和 formContainer
  - 协助书鸿完成页面助交互（panel & transation)————建议暂定全部modals和routes
  - 完成 tokenList，ordersList
  - 完成 locales orders部分
  - 优化 modal container，优化 getModel, 封装 ListModel
- 其他
  - Config
  - Account
  - Settings
  - Transactions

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













