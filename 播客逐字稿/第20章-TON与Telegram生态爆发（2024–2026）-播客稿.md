# 第20章：TON与Telegram生态爆发（2024–2026）- 播客逐字稿

---

## 开场白

大家好，欢迎收听《从比特币到全球价值互联网》系列播客。我是你们的主播。

今天我们要聊的是TON与Telegram生态的爆发。2024年7月，一款名叫Hamster Kombat的Telegram小游戏创下了3亿月活的惊人纪录。这个数字超过了绝大多数独立App的全球用户量。与此同时，TON链上的USDT授权发行量在5个月内从零飙升至10亿美元，日活跃地址数首次超过以太坊。

这一切的背后，是一个被称为TON的区块链网络与全球9.5亿月活用户的Telegram超级应用的深度耦合。TON正在回答一个困扰区块链行业十多年的终极问题：如何让普通人真正使用区块链？

今天我们就来深入解析TON的技术架构、Telegram生态的爆发逻辑，以及这场超级应用加区块链实验的机遇与挑战。

---

## 正文

### TON的前世今生

TON的故事始于2017年。Telegram创始人Nikolai Durov也就是Pavel Durov的哥哥，数学天才，曾两次获得ACM国际大学生程序设计竞赛世界总决赛冠军，带领团队开始设计一个全新的区块链协议，目标是为Telegram近10亿用户提供去中心化的价值传输层。这个项目最初被命名为Telegram Open Network，其代币被称为Gram。

2018年，Telegram发起了两轮私募，仅接受美元、欧元等法币参与，共筹集约17亿美元，创下当时史上最大ICO纪录。投资者包括硅谷顶级风投和加密基金，Gram代币的估值一度被推至极高位置。

然而命运在2019年急转直下。美国SEC证券交易委员会对Telegram发起诉讼，指控其Gram代币构成未经注册的证券发行。这场法律战持续了近一年。

关键节点是2020年5月12日，Telegram宣布中止TON区块链项目，与SEC达成和解，同意退还12.2亿美元给投资者，并支付1850万美元罚款。

Telegram退出后，一小部分开源开发者和Telegram比赛获胜者接手了TON代码库。他们将项目更名为The Open Network，由社区独立维护和发展。

TON发展时间线如下。2017年Nikolai Durov开始设计TON协议。2018年两轮私募筹集17亿美元Gram代币。2019年SEC发起诉讼。2020年Telegram退出，社区接手更名为The Open Network。2021年TON逐步恢复开发生态初步建立。2022年Fragment上线即ton域名拍卖，TON Space钱包推出。2023年TON生态加速发展DeFi和游戏项目涌现。2024年Mini App爆发，Notcoin、Hamster Kombat引爆全球。2025年Telegram正式指定TON为唯一区块链基础设施。

这个从中心化到去中心化的转折，反而成为TON最大的叙事优势，它证明了即使没有中心化公司的直接控制，一个区块链项目也能凭借技术优势和生态惯性实现爆发式增长。

尽管Telegram在2020年退出了TON的直接开发，但两者之间的关系从未真正断裂。

2022年10月，Telegram推出Fragment平台，支持ton域名拍卖。2023年Telegram内置TON Space非托管钱包。2024年4月Telegram广告收益以TON支付，频道主分得50%。2025年1月Telegram正式指定TON为Mini App生态唯一区块链基础设施。2025年Telegram承诺独家接受Toncoin作为非法定支付货币。

这种关系可以用战略绑定来形容，Telegram不直接开发TON，但在产品层面给予TON排他性的集成支持。这使得TON成为唯一一个拥有超级应用流量入口的区块链。

### TON技术架构深度解析

TON白皮书将其定义为第五代区块链，其核心设计理念是以自下而上的方式重构传统区块链协议，以舍弃与传统EVM的互操作性为代价，实现对高并发和高可扩展性的极致追求。

传统区块链如以太坊是兼容性优先、单线程执行、静态分片或不分片、通用型设计。TON的思路是性能优先、完全并行执行基于Actor模型、无限动态分片、为大规模采用而生的专用设计。

TON中所有数据包括合约状态、代码、消息都以Cell细胞为基本单元存储，构成一个有向无环图DAG。

每个Cell最多存储1023比特数据，每个Cell最多有4个引用指向其他Cell，每个Cell有由比特和引用计算出的唯一哈希值，哈希依赖关系使得循环数据结构不可能存在，标准序列化格式是Bag of Cells即BoC，数据结构定义使用TL-B模式语言类似Protocol Buffers。

Gas机制与安全考量方面，不同深度的Cell数据处理所需Gas不同，越深的Cell Gas越高。这一设计防止恶意用户通过构造浅层Cell进行DoS攻击，但也要求开发者在设计合约时注意数据结构的深度优化。

TON采用基于Actor模型的账户系统，与以太坊的Account模型有本质区别。

TON账户有四种状态：nonexist不存在即账户从未被操作过无余额无代码，uninit未初始化即已收到Toncoin转账有余额但无智能合约代码，active活跃即已部署代码和初始数据可处理消息，frozen冻结即存储费用逾期未付账户被冻结，超过最大限额则被彻底删除。

关键区别是，在TON中所有钱包地址本质上都是智能合约即抽象账户，只是未被初始化。这意味着TON从底层就原生支持账户抽象Account Abstraction，不需要像以太坊那样通过ERC-4337等额外协议层来实现。

TON地址由两部分组成：workchain_id和account_id，其中workchain_id按照超立方体路由算法编码，承载路由寻址功能。

无限分片范式是TON最具野心的技术设计。TON将分片做到了极致，提出无限分片范式。

TON的四层链结构包括：MasterChain主链，为所有分片链带来最终性，全局配置和系统智能合约，workchain_id等于负1。WorkChain工作链，一组有自定义规则的分片链，理论上可创建2的60次方个工作链，当前是Basechain id等于0。ShardChain分片链，一组账户链的集合，动态拆分和合并以适应负载变化，负载增加时细分负载减少时合并。AccountChain账户链，与某个账户相关的一系列交易，通常为虚拟概念。

超立方体路由算法用于跨分片链消息通信的路由发现，确保数据包沿最短路径传输。用户可提供路由路径的有效证明通常是Merkle Trie Root，节点直接承认消息可信性，无需逐跳验证。

TVM即TON Virtual Machine是TON的智能合约执行环境，其核心特性包括：执行模型是栈式虚拟机执行bitcode二进制格式，并行性基于Actor模型每个合约独立执行完全并行，交互方式是异步消息传递不保证原子性，时间排序是逻辑时间Lamport Time确定因果关系，错误处理是弹回消息Bounce机制失败时可重置状态，Gas计量是执行成本以gas计量转换为Toncoin支付。

与EVM的核心区别是，TVM中合约间交互是异步的，发送消息后不等待结果不保证原子性。这与以太坊EVM的同步调用模型完全不同。异步模型虽然增加了开发复杂度需要处理消息失败和弹回，但天然支持并行执行，是实现高吞吐量的关键。

智能合约开发语言包括Tolk高级语言当前推荐的主要开发语言编译器集成在Acton开发环境中，FunC中级语言C风格早期主要开发语言生态成熟，Tact高级语言类TypeScript风格较新的合约语言上手友好，Fift汇编语言Forth风格的低级语言用于底层操作。

TON采用BFT加PoS混合共识。任意Staker均可参与区块打包，选举治理合约定期从所有Stakers中随机选择验证者集群，验证者通过BFT算法达成共识并出块，作恶或出块错误的验证者将被罚没Stake，诚实出块获得奖励。2025年Accelerator升级将验证者角色细分为收集者Collator与验证者Validator，通过任务并行提升效率。

TON技术规格总览：实测峰值TPS达到104715在2024年11月官方宣布，理论TPS数百万级通过无限分片，出块时间约5秒，交易最终性约5秒，共识算法BFT加PoS，分片机制无限动态分片，虚拟机TVM栈式，Cell容量最多1023比特加4个引用，智能合约语言Tolk、FunC、Tact、Fift，网络协议ADNL，代币标准TEP标准包括Jetton、NFT、SBT。

### TON生态基础设施

TON Storage是与TON深度集成的去中心化文件存储系统，理念类似于IPFS但与TON区块链原生绑定。基于智能合约即存储的理念，使用Proof-of-Storage机制确保数据持久性，用户通过支付Toncoin来存储和检索文件，提高数据可用性和抗审查能力，适用于存储Mini App资源、用户数据、媒体文件等。

TON DNS提供类似互联网DNS的去中心化域名服务，支持ton顶级域名，域名以NFT形式存在可买卖转让，将人类可读的域名映射到TON地址或智能合约，通过Fragment平台进行域名拍卖2022年10月上线，热门域名如casino.ton、wallet.ton等拍卖价格达数万至数十万Toncoin。

TON Payments是一个类似比特币闪电网络的微支付通道网络，支持即时交易和极低费用的资产交换，2025年路线图中计划推出Layer 2支付网络测试阶段，未来将支持包括Jetton在内的多种代币资产，适用于高频交易、小游戏支付、内容打赏等场景。

TON Proxy是分布式网络代理增强DDoS攻击防护能力。TON Sites支持去中心化网站运行通过TON Proxy访问。TON Services支持TON原生DApp运行的服务层。

TON Connect协议是连接Telegram Mini App与区块链钱包的桥梁。2025年1月Telegram正式采用TON Connect作为Mini App生态的唯一区块链连接协议，提供SDK支持钱包列表展示、地址查询、交易请求等功能，当前版本为TON Connect 2，是Mini App中所有链上交互的基础设施。

Fragment是TON上的用户名市场，2022年10月28日上线，是Telegram在TON区块链上构建的用户名拍卖平台。支持ton域名和Telegram匿名号码的拍卖，使用Toncoin作为交易货币，开发者可通过Fragment将Stars收入兑换为Toncoin，是TON生态中最早的成功商业应用之一。

### Telegram Mini App：Web3的超级入口

Mini App是完全嵌入在Telegram环境中的Web应用程序，提供类似原生应用的用户体验。

Mini App的核心特征包括：使用JavaScript构建，嵌入在Telegram内运行，支持TON Connect连接钱包，支持20个支付提供商包括Google Pay、Apple Pay等，支持Telegram Stars支付。

TON Space是非托管钱包，内置在Telegram中，支持Stars支付手续费，支持BTC、ETH、USDT、TON。

Mini App的关键优势在于用户体验的无缝性。用户不需要离开Telegram、不需要下载新App、不需要理解私钥和助记词，一切操作都在熟悉的聊天界面中完成。这种零摩擦体验是传统Web3应用无法比拟的。

Mini App爆发时间线如下。2023年Telegram开始测试Mini App功能。2024年3月Hamster Kombat上线迅速走红。2024年5月Notcoin上线Binance引爆Mini App热潮。2024年6月TON日活跃地址数首次超过以太坊。2024年7月Hamster Kombat创下3亿月活峰值。2024年9月Hamster Kombat空投TON网络过载中断3小时。2025年1月Telegram正式指定TON为Mini App唯一区块链基础设施。2025年4月Telegram推出App Center用户可在平台内探索第三方应用。2025年4月TON与中国游戏巨头KingNet超1亿用户达成战略合作。

代表性Mini App项目包括：Notcoin点击挖矿，约4000万总用户600万日活，2024年5月上线Binance，NOT代币吸引超3000万用户交易，TON官方扶持项目。Hamster Kombat模拟经营，峰值3亿月活，2024年3月推出9月空投后用户流失超86%，11月仅剩5200万活跃用户。Catizen游戏约2000万用户，TON官方投资2024年热门Mini App。Yescoin游戏数千万用户，获The Open League竞赛第二名及奖金支持。Blum交易所数千万用户，加密交易相关Mini App。DOGS Meme大规模用户，2024年8月空投引发TON网络中断3小时。

2024年，Tap-to-Earn点击赚取代币成为Telegram Mini App中最火爆的模式。Notcoin和Hamster Kombat先后引爆全球关注，TON链上超过1亿人参与Tap-to-Earn游戏。

然而这种模式的可持续性受到了严重质疑。Tap-to-Earn的死亡螺旋是这样的：空投预期吸引大量用户，用户增长带来代币价格炒作，空投落地早期用户抛售，代币价格暴跌Hamster Kombat代币HMSTR跌幅超80%，用户大量流失Hamster Kombat流失率超86%，生态陷入低谷。

Hamster Kombat的案例最为典型，3亿月活的峰值在空投后迅速缩水至5200万，代币HMSTR从高点暴跌。这暴露了纯投机驱动模式的根本问题，没有真实使用价值的代币激励无法维持用户留存。

关键教训是，Mini App的成功不能依赖空投预期这一单一驱动力。真正可持续的Mini App需要提供独立于代币激励的真实使用价值，无论是娱乐、社交、支付还是工具功能。

### Telegram Stars：加密货币的用户抽象方案

Telegram Stars是Telegram推出的应用内虚拟货币，用于在Telegram生态内进行数字商品和服务的交易。

Stars运作机制是，用户通过iOS或Android应用内购买IAP用法定货币直接购买Stars，在Mini App中消费数字商品或服务，开发者获得约70%收入Telegram抽成约30%，开发者通过Fragment平台将Stars兑换为Toncoin。

Stars的关键参数：定价约100 Stars约等于1.49美元通过IAP，开发者分成约70%，购买方式iOS或Android IAP、Telegram内法定货币，兑换方式通过Fragment兑换为Toncoin，支付范围Mini App内数字商品和服务。

Stars的真正价值在于它是一种加密抽象Crypto Abstraction解决方案。用户不需要理解Toncoin、区块链、Gas费等概念，用户只需要用法币购买Stars在Mini App中消费，开发者在后台将Stars兑换为Toncoin。TON Space钱包甚至支持用Stars支付链上交易的手续费。

这种设计巧妙地将区块链复杂性隐藏在用户体验之下，让普通用户在不知不觉中使用区块链基础设施。这正是Web3行业多年来追求的用户无感知体验。

### USDT on TON：稳定币的爆发式增长

USDT在TON链上的增长速度令人瞩目。2024年4月USDT正式部署在TON链上，2024年6月突破5.8亿美元，2024年7月约7.3亿美元，2024年9月突破10亿美元仅5个月，2025年初约14.3亿美元。TON已稳居USDT发行量第四大区块链，仅次于Ethereum、Tron和BSC。

USDT on TON的快速增长得益于多重因素。Telegram内直接转账，USDT已集成至Telegram应用内用户可在聊天中直接发送USDT。Mini App支付场景，大量Mini App接受USDT作为支付手段。低费用快速确认，TON的5秒最终性和低Gas费适合日常支付。TON Space钱包，内置钱包降低了用户使用门槛。全球汇款需求，Telegram在发展中国家的高渗透率使USDT成为跨境汇款的理想工具。

除了USDT，TON还在推进更广泛的稳定币生态。与Ethena合作整合其总锁仓价值超60亿美元的合成美元资产USDe。支付服务商RedotPay已支持Toncoin与USDT，接入Apple Pay、Google Pay、支付宝，可在全球超1.3亿线下商户使用。TON原生稳定币项目也在开发中。

### TON DeFi生态

DeFi项目概览。Tonstakers是流动性质押，总锁仓价值排名所有应用第一，年化率约4%，总质押TON超2700万枚。Bemo是质押协议，总锁仓价值排名第二约3142万美元。STON.fi是DEX流动性聚合，推出Omniston去中心化流动性聚合协议。DeDust是DEX，TON/USDT池总锁仓价值超2亿美元2024年6月。Evaa是借贷协议，TON生态主要借贷平台。Storm Trade是永续合约DEX，2025年2月达到总锁仓价值最高峰。FIVA是收益代币化，推出几天内总锁仓价值达100万美元交易量2800万美元。

TON的DeFi总锁仓价值经历了剧烈波动。2024年3月至6月总锁仓价值增长26.95倍达到约6.15亿美元，由Mini App热潮驱动。2025年5月总锁仓价值回落至约1.15亿美元排名第36位。

这种暴涨暴跌反映了TON生态当前的核心问题，用户增长主要由投机驱动而非真实金融需求。当空投热潮退去，大量资金和用户随之流失。

TON的DeFi生态面临一些独特挑战。异步合约模型方面，TVM的异步消息传递使得DeFi协议设计更加复杂，闪电贷、套利等常见DeFi操作需要不同的实现方式。语言生态不成熟方面，FunC、Tolk的开发者社区远小于Solidity，DeFi协议开发成本更高。流动性碎片化方面，多个DEX并存流动性分散。用户留存率低方面，Mini App用户转化为DeFi用户的比例仍然很低。

### Pavel Durov事件与TON的治理危机

2024年8月24日，Telegram创始人兼CEO Pavel Durov在法国巴黎布尔歇机场被捕，这一事件对TON生态造成了巨大冲击。

事件影响链如下。Pavel Durov被捕2024年8月24日，TON币价24小时跌幅近11%从6.7美元跌至5美元，进一步跌至3.4美元跌幅近50%，市场对TON与Telegram关系的担忧加剧，TON基金会更加重视监管合规，2025年3月Durov回归公众视野。

法国警方依据刚签发的搜查令实施逮捕，指控包括恐怖主义、洗钱、欺诈、贩毒等，这些指控与Telegram平台的监管缺失有关。Durov最高可能面临20年监禁。

Durov事件后，TON基金会加速了治理结构的调整。2025年1月15日，Kingsway Capital创始人Manuel Stotz被任命为TON基金会新任总裁。2025年4月24日，MoonPay联合创始人Maximilian Crown被任命为首席执行官。2025年初，前总裁Steve Yun发起风投基金TVM Ventures，首期规模1亿美元。

这些人事变动传递了一个明确信号，TON基金会正在从技术社区驱动转向专业化机构管理，以应对日益严峻的全球监管环境。

TON基金会正积极调整其全球合规策略。积极与美国监管机构沟通，自托管钱包计划于2025年第二季度在美国推出，自2023年11月起在非洲国家开启推广随后拓展至中东、欧洲及亚太，聘请具有合规背景的高管团队。

### TON与其他区块链的对比

技术对比方面，TON采用BFT加PoS共识，Ethereum采用PoS Casper，Solana采用Tower Consensus加PoS。执行模型方面，TON是Actor模型完全并行，Ethereum是EVM单线程串行，Solana是Sealevel并行依赖分组。分片方面，TON是无限动态分片，Ethereum是64个静态分片，Solana不支持分片。理论TPS方面，TON是数百万级，Ethereum约15 Layer1，Solana约65000。实测峰值TPS方面，TON是104715，Ethereum约15到30，Solana约65000。出块时间方面，TON约5秒，Ethereum约12秒，Solana约400毫秒。最终确认方面，TON约5秒，Ethereum约10到15分钟，Solana约6.4秒。合约语言方面，TON是Tolk、FunC、Tact，Ethereum是Solidity、Vyper，Solana是Rust、C。账户模型方面，TON是Actor模型原生抽象账户，Ethereum是Account模型，Solana是Account模型。数据存储方面，TON是Cell有向无环图，Ethereum是Merkle Patricia Trie，Solana是Accounts Forest。

TON的核心竞争优势有七个。第一，超级应用流量入口，背靠约9.5亿月活Telegram用户其中约5亿为Mini App用户，这是其他区块链无法比拟的用户基础。第二，无缝用户体验，用户在Telegram内直接使用钱包无需切换应用，模糊化Web2与Web3的界限。第三，零门槛入门，不需要理解私钥、助记词，TON Space支持Stars支付手续费，法币到Stars到链上资产的无感转换。第四，高可扩展性，无限分片架构理论上可支撑十亿级用户，实测峰值TPS超10万。第五，快速最终性，5秒出块和最终确认适合日常支付场景。第六，稳定币集成，USDT on TON快速增长至14.3亿美元支持Telegram内直接转账。第七，多链资产支持，2026年初TON Wallet已支持BTC和ETH的存储与转账。

TON也面临显著的挑战。开发者生态薄弱，FunC、Tolk开发者远少于Solidity、Rust，DeFi协议开发成本高。EVM不兼容，无法复用以太坊生态的成熟工具和协议。异步合约复杂，TVM的异步模型增加了DeFi协议设计难度。用户留存率低，Mini App用户投机性强空投后大量流失。中心化风险，过度依赖Telegram单一平台，平台政策变化可能影响整个生态。监管风险，Pavel Durov事件暴露了Telegram平台的法律风险。总锁仓价值深度不足，DeFi总锁仓价值远低于Ethereum、Solana等成熟生态。

### TON生态的投资与基金

TON基金会设立了多项投资计划来推动生态发展。TONcoin.Fund规模2.5亿美元投资生态项目。Open League规模1.5亿美元拨款激励计划，已发放超4500万美元奖励。TVM Ventures规模1亿美元，前总裁Steve Yun发起的风投基金。

外部投资方面，2024年9月Foresight Ventures加Bitget投资3000万美元。2024年10月Gate.io投资1000万美元。2025年3月Sequoia Capital、Ribbit、Benchmark等持有超4亿美元Toncoin。

值得注意的是，美国顶级VC红杉、Ribbit、Benchmark持有大量Toncoin，这为TON在美国市场的发展提供了潜在的资本支持。

### 2025到2026年TON的未来路线图

技术路线图方面，Accelerator升级实现无限分片机制验证者功能分离，状态是主网升级中。Layer 2支付网络类似闪电网络的微支付通道，状态是测试阶段。BTC Teleport TON与比特币网络间的资产跨链，状态是已落地。TON Proxy新版本增强DDoS防护，状态是开发中。验证者激励强化优化Staking经济模型，状态是持续进行。

生态发展方向有五个。PayFi支付金融化，利用USDT on TON和Telegram支付场景推动稳定币在日常交易中的使用。RWA现实世界资产上链，探索资产代币化在TON上的应用。AI加TON，与AI Agent操作系统ElizaOS启动赏金计划，探索AI Agent在TON上的应用场景。DePIN去中心化物理基础设施，利用TON Storage和全球节点网络。全球化合规，重点拓展美国、中东、亚太市场，建立合规的支付和金融服务。

关键数据总览。Telegram月活用户约9.5亿2024年。Telegram Mini App用户约5亿2024年7月。TON链上总激活钱包约888.97万。TON日活跃地址峰值超165.7万。TON日新增地址峰值超70万。USDT on TON约14.3亿美元。TON历史最高市值超250亿美元。Telegram 2024年营收14亿美元同比增长308%。Telegram 2024年净利润5.4亿美元。

### TON的核心问题与反思

TON最大的优势与Telegram的深度绑定同时也是其最大的风险。

核心矛盾是，如果TON的成功完全依赖于Telegram的流量入口，那么TON本质上不是一个独立的区块链，而是Telegram的附属基础设施。一旦Telegram改变策略例如支持其他区块链、限制Mini App功能、或因监管原因切断与TON的联系，整个生态将面临毁灭性打击。

Pavel Durov被捕事件已经暴露了这种风险，一个中心化人物的法律问题就能导致TON币价在24小时内暴跌近50%。

TON生态的另一个核心问题是用户质量。用户漏斗分析如下：Telegram月活用户9.5亿，Mini App用户约5亿，参与Tap-to-Earn的用户约1亿，创建TON钱包的用户约8890万，真正使用DeFi、支付等链上功能的用户极少数。转化率极低，绝大多数Mini App用户从未进行过任何有意义的链上交互。

这意味着TON虽然拥有令人瞩目的触达用户数，但真正的链上活跃用户远低于表面数据。如何将Mini App的流量转化为真实的链上经济活动，是TON生态面临的最大挑战。

从Notcoin到Hamster Kombat，TON生态的增长主要由空投预期驱动。这种模式的问题在于：用户动机不纯，大多数用户参与Mini App是为了获取空投而非使用产品。留存率极低，空投后用户大量流失Hamster Kombat流失率超86%。代币抛压，空投释放大量代币导致价格暴跌。恶性循环，价格暴跌导致新用户减少生态萎缩。

TON的开发者生态远不如Ethereum和Solana成熟。FunC、Tolk的学习曲线陡峭开发者社区小，DeFi协议的异步合约设计复杂度高，缺乏成熟的开发工具链如Hardhat、Foundry等EVM工具的等效物，安全审计资源稀缺。

### TON与全球价值互联网

在本书的六大主线中，TON直接对应第五条，TON可能是第一个真正触达10亿用户的Web3网络。

TON的独特之处在于，它不是试图让用户走进Web3，而是将Web3推入用户已经使用的应用。这种逆向渗透策略可能是区块链实现大规模采用的唯一可行路径。

TON能否真正成为全球价值互联网的关键基础设施，取决于它能否回答以下问题。如何提高用户留存？挑战是空投驱动的用户不忠诚，可能的解决方向是构建独立于代币激励的真实使用场景。如何降低对Telegram的依赖？挑战是平台风险，可能的解决方向是发展独立的DApp生态和开发者社区。如何解决异步合约的开发难题？挑战是开发者门槛高，可能的解决方向是推广Tact语言完善开发工具链。如何应对全球监管？挑战是合规成本高，可能的解决方向是聘请合规团队分区域合规运营。如何实现可持续的商业模式？挑战是DeFi总锁仓价值低迷，可能的解决方向是发展支付、RWA等非投机性应用。

TON的两种未来。情景一乐观路径，Mini App找到可持续的商业模式如支付、社交、工具，USDT on TON成为全球汇款基础设施，TON独立开发者生态成熟，监管合规化完成，TON成为真正触达10亿用户的Web3网络。情景二悲观路径，Tap-to-Earn泡沫破裂后生态持续萎缩，Telegram因监管压力限制Mini App功能，开发者生态无法突破EVM的先发优势，TON沦为Telegram的内部代币而非独立公链，用户最终回流至Web2应用。

---

## 总结

好了，我们来总结一下今天的核心内容。

TON起源方面，2017年由Telegram团队开发，2020年因SEC诉讼退出，社区接手更名The Open Network。

技术架构方面，Cell数据结构、Actor模型、无限动态分片、TVM异步虚拟机，实测峰值TPS超10万。

Mini App爆发方面，Hamster Kombat创3亿月活，Notcoin引爆热潮，但空投后用户大量流失。

Telegram Stars方面，应用内虚拟货币，实现加密抽象，用户无需理解区块链即可使用。

USDT on TON方面，5个月内从零增长至10亿美元，稳居第四大USDT发行链。

Pavel Durov事件方面，2024年8月被捕，TON币价暴跌近50%，推动基金会治理变革。

核心优势方面，9.5亿Telegram用户入口、无缝用户体验、5秒最终性、无限分片。

核心风险方面，过度依赖Telegram、用户留存率低、投机驱动、开发者生态薄弱。

2025到2026年方向方面，Accelerator升级、Layer 2支付、PayFi、RWA、AI加TON、全球化合规。

核心观点是，TON是区块链行业十年来最接近大规模采用的实验。它拥有其他区块链梦寐以求的9.5亿用户入口和无缝用户体验，但同时也面临着超级应用依赖症、投机驱动不可持续、开发者生态薄弱等根本性挑战。TON的最终成败不取决于它的技术有多先进，而取决于它能否将Mini App的流量转化为真实的、可持续的链上经济活动。如果TON能够跨越从空投用户到真实用户的鸿沟，它确实有可能成为第一个真正触达10亿用户的Web3网络，但这需要时间、耐心，以及对商业本质的回归。

---

## 下期预告

下一章我们将探讨AI与区块链的融合。当AI Agent拥有钱包、拥有资产、能够自主交易，链上的用户将不再只是人类。Coinbase推出的Agentic Wallets是什么？Bittensor的去中心化AI经济网络如何运作？去中心化GPU市场如何降低AI算力成本？敬请期待。

---

## 结束语

感谢大家收听今天的播客。如果你觉得内容有价值，欢迎订阅、点赞、分享给更多朋友。我们下期再见。
