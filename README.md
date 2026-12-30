# 小红书数据 API · 小红书数据采集（Xiaohongshu / RedNote API）：笔记、评论、博主、热点、蒲公英

**小红书数据采集 · 小红书 API 接口 · 小红书笔记搜索 · 小红书评论采集 · 小红书博主数据 · 小红书热点 · 蒲公英达人报价。**

这个仓库是 [okdata](https://okdata.online/zh/?src=gh-xiaohongshu-api) 的小红书接口示例：45 个接口在线可用，一个 API Key 调用，按次计费（$0.012 起），不用订阅。不用登录平台账号，不用 Cookie，不开浏览器，所以也不存在账号被风控的问题。

[免费注册拿 Key（新注册的账户一般自带 $0.20 试用额度）](https://okdata.online/zh/signup/?src=gh-xiaohongshu-api) · [全部接口文档](https://okdata.online/zh/apis/?src=gh-xiaohongshu-api) · [接入 AI（MCP）](https://okdata.online/zh/mcp/?src=gh-xiaohongshu-api)

## 接口清单

| 接口 | 说明 | 价格 | 路径 |
|---|---|---|---|
| [小红书笔记搜索](https://okdata.online/zh/apis/xiaohongshu/notes/search/?src=gh-xiaohongshu-api) | 按关键词搜笔记，可按最新或最热，带图片和作者。 | $0.045 / 次 | `GET /v1/xiaohongshu/search/notes` |
| [小红书笔记详情](https://okdata.online/zh/apis/xiaohongshu/notes/get/?src=gh-xiaohongshu-api) | 一篇笔记的全文、全部图片（视频笔记只给封面，不含视频文件链接）、点赞、收藏和评论数。 | $0.045 / 次 | `GET /v1/xiaohongshu/get/note` |
| [小红书笔记评论](https://okdata.online/zh/apis/xiaohongshu/notes/comments/list/?src=gh-xiaohongshu-api) | 笔记下的评论，带点赞和回复数。 | $0.06 / 次 | `GET /v1/xiaohongshu/list/note_comments` |
| [小红书博主信息](https://okdata.online/zh/apis/xiaohongshu/users/get/?src=gh-xiaohongshu-api) | 博主的粉丝、获赞与收藏、笔记数和简介。 | $0.022 / 次 | `GET /v1/xiaohongshu/get/user` |
| [小红书博主笔记列表](https://okdata.online/zh/apis/xiaohongshu/users/notes/list/?src=gh-xiaohongshu-api) | 博主发布的笔记，从新到旧。 | $0.035 / 次 | `GET /v1/xiaohongshu/list/user_notes` |
| [小红书热点话题](https://okdata.online/zh/apis/xiaohongshu/trends/list/?src=gh-xiaohongshu-api) | 小红书当前推荐给创作者的热点话题，带热度。 | $0.035 / 次 | `GET /v1/xiaohongshu/list/trends` |
| [小红书蒲公英达人搜索](https://okdata.online/zh/apis/xiaohongshu/pgy/creators/search/?src=gh-xiaohongshu-api) | 在小红书官方达人广场「蒲公英」按笔记内容或昵称找达人，可按粉丝数和笔记类型筛选，按粉丝、互动、阅读或报价排序。返回粉丝数、日常笔记阅读和互动中位数、内容类目，以及图文和视频笔记报价（元）。 | $0.045 / 次 | `GET /v1/xiaohongshu/search/pgy_creators` |
| [小红书蒲公英达人详情](https://okdata.online/zh/apis/xiaohongshu/pgy/creators/get/?src=gh-xiaohongshu-api) | 达人在蒲公英上的资料：粉丝数、获赞与收藏、阅读和互动中位数、内容和特色标签、笔记和直播的签约机构（ext.agency、ext.live_agency，个人博主为 null），以及图文和视频笔记的报价（元）和是否开放接单。 | $0.045 / 次 | `GET /v1/xiaohongshu/get/pgy_creator` |
| [小红书商城商品搜索](https://okdata.online/zh/apis/xiaohongshu/shop/products/search/?src=gh-xiaohongshu-api) | 按关键词搜小红书商城商品，每页最多 20 件：标题、现价和原价（元）、图片、已售件数和店铺。部分页面没有已售件数。某页不满 20 件不代表到底。 | $0.022 / 次 | `GET /v1/xiaohongshu/search/shop_products` |
| [小红书商城商品评价](https://okdata.online/zh/apis/xiaohongshu/shop/products/reviews/list/?src=gh-xiaohongshu-api) | 小红书商城商品的买家评价，每页最多 20 条：星级、内容、购买的款式、晒图、点赞数和发布日期；ext 里有买家给服务和物流的评分以及评价标签（有则给出）。部分情况只有第一页。 | $0.022 / 次 | `GET /v1/xiaohongshu/list/shop_product_reviews` |
| [小红书图片搜索](https://okdata.online/zh/apis/xiaohongshu/images/search/?src=gh-xiaohongshu-api) | 按关键词搜图片，每条是一张图片和它所在的笔记：原图、笔记标题、正文、作者、点赞、评论和收藏。这里没有分享数，笔记详情里有。 | $0.022 / 次 | `GET /v1/xiaohongshu/search/images` |
| [小红书评论回复](https://okdata.online/zh/apis/xiaohongshu/comments/replies/list/?src=gh-xiaohongshu-api) | 按一级评论 ID 和所在笔记 ID 取评论下的回复：内容、回复者、点赞和发布时间。评论不存在时和没有回复一样，返回空结果。 | $0.035 / 次 | `GET /v1/xiaohongshu/list/comment_replies` |
| [小红书话题笔记](https://okdata.online/zh/apis/xiaohongshu/topics/notes/list/?src=gh-xiaohongshu-api) | 话题（标签）页下最热的笔记，一次约 10 篇：标题、正文、作者、点赞、评论、收藏、分享、图片和话题标签。 | $0.035 / 次 | `GET /v1/xiaohongshu/list/topic_notes` |
| [小红书话题详情](https://okdata.online/zh/apis/xiaohongshu/topics/get/?src=gh-xiaohongshu-api) | 按话题页 ID 取一个话题（标签）：名称、简介、浏览量、页面上显示的讨论人数和话题链接。 | $0.022 / 次 | `GET /v1/xiaohongshu/get/topic` |
| [小红书账号搜索](https://okdata.online/zh/apis/xiaohongshu/users/search/?src=gh-xiaohongshu-api) | 按关键词找账号：用户 ID、小红书号、昵称、头像、粉丝数（App 显示的约数）和官方认证。 | $0.035 / 次 | `GET /v1/xiaohongshu/search/users` |
| [小红书商城商品详情](https://okdata.online/zh/apis/xiaohongshu/shop/products/get/?src=gh-xiaohongshu-api) | 按商品 ID 取小红书商城的一件商品：标题、现价和原价（元）、图片、已售件数、评分、评价数和店铺。看到的是 App 海外用户的商品页，促销可能和国内用户看到的不同。 | $0.022 / 次 | `GET /v1/xiaohongshu/get/shop_product` |
| [小红书搜索联想词](https://okdata.online/zh/apis/xiaohongshu/keywords/related/?src=gh-xiaohongshu-api) | 在小红书搜索框输入关键词时给出的联想词，按它的顺序排，一次约 10 个。只有词和名次，没有指数。 | $0.022 / 次 | `GET /v1/xiaohongshu/related/keywords` |
| [小红书视频笔记详情（视频地址）](https://okdata.online/zh/apis/xiaohongshu/videos/get/?src=gh-xiaohongshu-api) | 按 ID 或链接取一篇视频笔记：标题、正文、作者、点赞、评论、收藏和分享，加上视频文件地址、时长和封面、平台生成的字幕（有的话），以及是否为报备的品牌合作笔记。只用于视频笔记；图文笔记用笔记详情。 | $0.06 / 次 | `GET /v1/xiaohongshu/get/video` |
| [小红书蒲公英关键词搜索指数](https://okdata.online/zh/apis/xiaohongshu/pgy/keywords/history/?src=gh-xiaohongshu-api) | 关键词在小红书上最近约三个月（时间范围由平台定）的逐日搜索指数，带每天的相关笔记数、曝光、阅读和互动。搜索指数是平台的度量，不是搜索次数。 | $0.045 / 次 | `GET /v1/xiaohongshu/history/pgy_keyword` |
| [小红书蒲公英关联词](https://okdata.online/zh/apis/xiaohongshu/pgy/keywords/related/?src=gh-xiaohongshu-api) | 小红书用户搜一个词之前和之后还会搜的词，一次最多约 100 个，各带相关度名次、搜索指数、相关笔记数和阅读量。用来拓词选题。 | $0.045 / 次 | `GET /v1/xiaohongshu/related/pgy_keywords` |
| [小红书蒲公英达人粉丝画像](https://okdata.online/zh/apis/xiaohongshu/pgy/creators/audience/get/?src=gh-xiaohongshu-api) | 按蒲公英达人 ID 取粉丝画像：性别、年龄段、省份、城市、兴趣和手机品牌各段的占比，以及数据所属日期。 | $0.045 / 次 | `GET /v1/xiaohongshu/get/pgy_creator_audience` |
| [小红书蒲公英达人数据表现](https://okdata.online/zh/apis/xiaohongshu/pgy/creators/metrics/?src=gh-xiaohongshu-api) | 按蒲公英达人 ID 取近 30 或 90 天日常或合作笔记的表现：笔记数和视频笔记数，曝光、阅读、互动和涨粉中位数，互动率、完播率，点赞过百和过千的笔记占比，超过多少同类达人，以及曝光和阅读的来源占比。完整视图另有逐篇笔记数据和约半年前笔记的长尾阅读。 | $0.045 / 次 | `GET /v1/xiaohongshu/metrics/pgy_creator` |
| [小红书蒲公英达人笔记](https://okdata.online/zh/apis/xiaohongshu/pgy/creators/notes/list/?src=gh-xiaohongshu-api) | 按蒲公英达人 ID 取一页蒲公英「笔记案例」：阅读、点赞、收藏、外溢进店人数、是否合作及合作品牌。可只看合作笔记或跨域合作笔记、只看图文或视频，按最新、阅读最多或互动最多排，按内容特征或类目筛，阅读数可只算自然流量。 | $0.075 / 次 | `GET /v1/xiaohongshu/list/pgy_creator_notes` |
| [小红书蒲公英达人粉丝趋势](https://okdata.online/zh/apis/xiaohongshu/pgy/creators/followers/history/?src=gh-xiaohongshu-api) | 按蒲公英达人 ID 取近 30 或 60 天每天的粉丝数，以及这段时间的净增和增长率。看达人是在稳定涨粉，还是突然掉粉或刷粉。 | $0.045 / 次 | `GET /v1/xiaohongshu/history/pgy_creator_follower` |
| [小红书蒲公英相似达人](https://okdata.online/zh/apis/xiaohongshu/pgy/creators/related/?src=gh-xiaohongshu-api) | 按蒲公英达人 ID 取蒲公英推荐的相似达人：ID、昵称、小红书号、所在地、内容类目、粉丝数、阅读和互动中位数，以及图文和视频笔记报价（元）。一页 4 位，通常共几位到几十位。 | $0.045 / 次 | `GET /v1/xiaohongshu/related/pgy_creators` |
| [小红书蒲公英内容广场热门笔记](https://okdata.online/zh/apis/xiaohongshu/pgy/notes/trending/?src=gh-xiaohongshu-api) | 蒲公英内容广场的热门笔记榜：小红书热门、产品种草、电商推广、蒲公英合作、客资收集、电商热门、种草直达、应用推广 8 个榜，看整榜或只看和某些词有关的，近 3、7、14 或 30 天，可只要图文或视频。每篇有标题、发布时间、阅读、点赞、收藏、评论、图片，以及达人的 ID、昵称和粉丝数。每个榜只有前 100 篇。 | $0.045 / 次 | `GET /v1/xiaohongshu/trending/pgy_notes` |
| [小红书蒲公英达人合作成本概览](https://okdata.online/zh/apis/xiaohongshu/pgy/creators/costs/metrics/?src=gh-xiaohongshu-api) | 按蒲公英达人 ID 取预估合作成本：图文和视频笔记的预估 CPM、单次互动、单次阅读和单个进店成本，各带优于多少同类达人；单篇笔记曝光、阅读、互动和进店的中位数；近 30 天粉丝增长和发文数；邀约回复率、「好联系」和「活跃」标记；蒲公英标注的亮点、内容类目占比和合作过的行业。可看日常或合作笔记口径。 | $0.045 / 次 | `GET /v1/xiaohongshu/metrics/pgy_creator_cost` |
| [小红书蒲公英达人粉丝概览](https://okdata.online/zh/apis/xiaohongshu/pgy/creators/followers/metrics/?src=gh-xiaohongshu-api) | 按蒲公英达人 ID 取粉丝质量：粉丝数和近 30 天净增，以及活跃、互动、阅读和购买粉丝各有多少、占全部粉丝的比例和超过多少同类达人。 | $0.045 / 次 | `GET /v1/xiaohongshu/metrics/pgy_creator_follower` |
| [小红书蒲公英达人核心数据趋势](https://okdata.online/zh/apis/xiaohongshu/pgy/creators/costs/history/?src=gh-xiaohongshu-api) | 按蒲公英达人 ID 取近 30 或 90 天每天的核心数据：CPM、单次互动、单次阅读和单个进店成本，单篇笔记曝光、阅读、互动和进店人数的中位数，以及整段的汇总。可看日常或合作笔记口径。 | $0.045 / 次 | `GET /v1/xiaohongshu/history/pgy_creator_cost` |
| [小红书蒲公英笔记数据](https://okdata.online/zh/apis/xiaohongshu/pgy/notes/get/?src=gh-xiaohongshu-api) | 按笔记 ID 取蒲公英给品牌看的这篇笔记数据：曝光、阅读、点赞、收藏、评论、分享和带来的关注，报备的合作品牌，品牌组件的点击率档位，以及标题、正文、图片、发布时间和达人。蒲公英只有自己达人的笔记数据，没有数据的笔记返回不存在。 | $0.045 / 次 | `GET /v1/xiaohongshu/get/pgy_note` |
| [小红书低粉爆文榜](https://okdata.online/zh/apis/xiaohongshu/notes/breakouts/list/?src=gh-xiaohongshu-api) | 小红书低粉爆文榜：小账号发出的爆款笔记，按分类和榜单日期取，最多 50 篇：标题、正文、作者和粉丝数、发布时间、点赞、收藏、评论和分享（按小红书显示的取，1w+ 记为 10000）。每天约 18:00（中国时间）更新前一天的榜。 | $0.016 / 次 | `GET /v1/xiaohongshu/notes/breakouts/list` |
| [小红书视频转文字](https://okdata.online/zh/apis/xiaohongshu/videos/transcript/get/?src=gh-xiaohongshu-api) | 按笔记 ID 或分享链接取小红书视频笔记里说的话：全文和带时间的分段，由语音识别从视频声音转写。支持 30 分钟以内的视频笔记；图文笔记没有。同一篇笔记再次查询直接返回已转好的文字。 | $0.095 / 次 | `GET /v1/xiaohongshu/get/video_transcript` |
| [小红书图文笔记图片取文字](https://okdata.online/zh/apis/xiaohongshu/notes/text/get/?src=gh-xiaohongshu-api) | 按笔记 ID 读出小红书图文笔记图片上的文字：每张图的文字（最多前 18 张）和合并后的全文，由文字识别读取，附笔记自带的标题和正文。同一篇笔记再次查询直接返回已读好的文字。 | $0.075 / 次 | `GET /v1/xiaohongshu/notes/text/get` |
| [小红书视频画面文字](https://okdata.online/zh/apis/xiaohongshu/videos/screen_text/get/?src=gh-xiaohongshu-api) | 按笔记 ID 读出小红书视频笔记画面上出现的文字：烧录字幕、花字和标题，从画面中抽帧读取（每 2 秒一帧；更长的视频均匀取 60 帧），带出现时间，重复的合并。说的话请用 xiaohongshu.videos.transcript.get。再次查询直接返回已读好的文字。 | $0.06 / 次 | `GET /v1/xiaohongshu/videos/screen_text/get` |
| [小红书图文笔记图片地址](https://okdata.online/zh/apis/xiaohongshu/notes/media/get/?src=gh-xiaohongshu-api) | 按笔记 ID 或链接取小红书图文笔记的图片地址：按顺序给出每张图的原图和尺寸。视频笔记用 xiaohongshu.videos.media.get。链接会过期，多数几小时内失效，请拿到后尽快下载。 | $0.06 / 次 | `GET /v1/xiaohongshu/get/note_media` |
| [小红书视频笔记文件地址](https://okdata.online/zh/apis/xiaohongshu/videos/media/get/?src=gh-xiaohongshu-api) | 按笔记 ID 或链接取小红书视频笔记的文件地址：各个清晰度（H.264 和 H.265，宽高、码率、大小）及备用链接，有单独音轨时一并给出，以及封面和时长。图文笔记用 xiaohongshu.notes.media.get。链接会过期，多数几小时内失效，请拿到后尽快下载。 | $0.06 / 次 | `GET /v1/xiaohongshu/get/video_media` |
| [小红书首页推荐](https://okdata.online/zh/apis/xiaohongshu/home/notes/list/?src=gh-xiaohongshu-api) | 小红书首页给未登录访客推荐的笔记，可取整个推荐流或某个频道（穿搭、美食、旅行等）：笔记 ID 及访问令牌、标题、封面、类型、点赞数和作者。每次约 20 条；推荐流每次调用都不一样，多调几次就能拿到更多。 | $0.022 / 次 | `GET /v1/xiaohongshu/list/home_notes` |
| [小红书蒲公英直播带货博主](https://okdata.online/zh/apis/xiaohongshu/pgy/live_creators/search/?src=gh-xiaohongshu-api) | 小红书官方达人广场「蒲公英」上的直播带货博主，可按昵称找：粉丝数、城市、内容和带货类目、场均观看、最高在线、客单价和场均销售额（蒲公英给出的区间）、近 30 天开播天数、接受的佣金和下一场直播预告。 | $0.045 / 次 | `GET /v1/xiaohongshu/search/pgy_live_creators` |
| [小红书问点点 AI 回答](https://okdata.online/zh/apis/xiaohongshu/ai_answers/get/?src=gh-xiaohongshu-api) | 小红书「问点点」对一个问题或关键词的 AI 回答：基于小红书笔记和全网内容写成的回答正文（ai_overview），以及它参考的笔记（organic，带链接、作者和点赞数）。回答由小红书生成，需要一些时间。 | $0.19 / 次 | `GET /v1/xiaohongshu/get/ai_answer` |
| [小红书热门账号榜](https://okdata.online/zh/apis/xiaohongshu/users/trending/?src=gh-xiaohongshu-api) | 小红书热门账号榜，按分类取日榜（默认）、周榜或月榜，按名次最多 50 个：主页链接、昵称、头像和粉丝数；ext 里有这段时间新增的粉丝、点赞、收藏、评论、分享，以及发了几篇笔记。日榜每天 20:00（中国时间）出前一天的，周榜周一出，月榜每月 1 号出，默认取最新一期。 | $0.022 / 次 | `GET /v1/xiaohongshu/trending/users` |
| [小红书创作灵感](https://okdata.online/zh/apis/xiaohongshu/inspirations/list/?src=gh-xiaohongshu-api) | 小红书创作中心的「创作灵感」：推荐给创作者的话题和视频、图文模板，每页 30 个：ID、名称和参与笔记数（metrics.posts）；ext 里有类型（topic 话题、video_template 视频模板或 image_template 图文模板）和配图。 | $0.022 / 次 | `GET /v1/xiaohongshu/list/inspirations` |
| [小红书商城相关商品](https://okdata.online/zh/apis/xiaohongshu/shop/products/related/?src=gh-xiaohongshu-api) | 按商品 ID（与 xiaohongshu.get.shop_product 相同）取小红书商城在这件商品旁推荐的相关商品，每页 20 件：商品 ID、链接、标题、价格（元）、图片和店铺 ID；ext 里有卡片上显示的全店销量（全店已售…）。 | $0.022 / 次 | `GET /v1/xiaohongshu/related/shop_products` |
| [小红书商城商品评价概览](https://okdata.online/zh/apis/xiaohongshu/shop/products/review_summary/get/?src=gh-xiaohongshu-api) | 小红书商城商品的评价汇总：评价总数、商城展示的评分、各星级的评价数、好评数、差评数和带图评价数、回头客评价数（在 ext），以及概括评价的标签。好评、差评这几类的数量以商城展示为准，这次没展示的为 null。没有评价的商品，或 ID 对不上任何商品时，评价数为 0。 | $0.022 / 次 | `GET /v1/xiaohongshu/get/shop_product_review_summary` |
| [小红书蒲公英笔记组件](https://okdata.online/zh/apis/xiaohongshu/pgy/notes/components/get/?src=gh-xiaohongshu-api) | 按笔记 ID 取品牌通过蒲公英挂在一篇小红书笔记上的组件：正文里的搜索词组件、评论区顶部的组件卡和笔记底部的组件（大多数笔记没有），每个返回类型、名称、搜索词、文案、按钮、App 内跳转链接和品牌账号。笔记没有某个组件时那一项为 null，一个组件都没有时三项都是 null。组件的点击率档位用 xiaohongshu.get.pgy_note（component_clicks）。 | $0.045 / 次 | `GET /v1/xiaohongshu/get/pgy_note_components` |
| [小红书热搜榜（热搜）](https://okdata.online/zh/apis/xiaohongshu/hot_searches/list/?src=gh-xiaohongshu-api) | 小红书当前的热搜榜：通常 20 个搜索词，按排名一次返回，每条带小红书显示的热度和搜索结果页链接，榜上给了标（热、新）的在 ext.label。小红书只显示约数（如 920.8w）时，heat 是换算成的整数（9,208,000），ext.heat_estimated 为 true；ext.read_at 是读取榜单的时间，最多比这次调用早约 1 小时。这些是搜索词，不是笔记：某个词下的笔记用 xiaohongshu.search.notes。小红书推荐给创作者的热点话题是另一张榜，用 xiaohongshu.list.trends。 | $0.012 / 次 | `GET /v1/xiaohongshu/list/hot_searches` |

## 快速开始

1. 在 [okdata 控制台](https://okdata.online/zh/signup/?src=gh-xiaohongshu-api) 用邮箱注册，拿到 `okd_` 开头的 Key。
2. 调一次接口：

```bash
export OKDATA_API_KEY=okd_...
curl -G "https://api.okdata.online/v1/xiaohongshu/search/notes" \
  -H "Authorization: Bearer $OKDATA_API_KEY" \
  --data-urlencode 'query=防晒霜 推荐'
```

Python 版在 [examples/quickstart.py](examples/quickstart.py)（只用标准库，会顺带演示翻页）：`python3 examples/quickstart.py`。

返回统一的结构：列表在 `data.items`，下一页用 `page.next_cursor` 传回 `cursor`，这次扣了多少钱在 `meta.billing.amount`，平台不提供的字段为 null 并在 `meta.unavailable` 里写明原因。

## 让 AI 直接用（MCP）

Claude Code：

```bash
claude mcp add --transport http --scope user okdata https://api.okdata.online/mcp --header "Authorization: Bearer $OKDATA_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "okdata": {
      "url": "https://api.okdata.online/mcp",
      "headers": {
        "Authorization": "Bearer okd_..."
      }
    }
  }
}
```

接好以后直接用中文说需求，比如「小红书笔记搜索：防晒霜 推荐」。AI 会先用免费的 `find`、`describe` 找接口和看价格，再用 `call` 取数据。

## 常见问题

**要登录平台账号吗？** 不用。数据是公开内容，okdata 在服务端获取，你的账号完全不参与。

**怎么收费？** 每个接口单独定价，表里写的就是一次调用的价格；按条计费的接口按实际返回条数算。新注册的账户一般自带 $0.20 试用额度，没有订阅。价格页：https://okdata.online/zh/pricing/?src=gh-xiaohongshu-api ，计费说明：https://okdata.online/zh/docs/billing/?src=gh-xiaohongshu-api

**和官方开放平台有什么区别？** 官方开放平台只能读授权给你的账号自己的数据，而且要企业资质和审核；这里是平台上任何人都能看到的公开数据，比如搜索结果、别人的笔记或视频、评论、热榜。

**能翻页吗？** 列表接口每页一次调用，把 `page.next_cursor` 原样传回 `cursor` 就是下一页，24 小时内有效。

**出错了怎么办？** 每个错误都有固定的 `code`、中文说明 `message_zh`，以及会不会扣费（`charged`）和要不要重试（`retry`）。全部错误码：https://okdata.online/zh/docs/errors/?src=gh-xiaohongshu-api

## English

Examples for the okdata Xiaohongshu (RedNote) API: 45 live endpoints behind one API key, pay per call from $0.012, no platform login or cookies. Sign up at https://okdata.online/signup/?src=gh-xiaohongshu-api, docs at https://okdata.online/apis/?src=gh-xiaohongshu-api, MCP at https://okdata.online/mcp/?src=gh-xiaohongshu-api.

## License

MIT. The data comes from the okdata API; its terms apply to API use.
