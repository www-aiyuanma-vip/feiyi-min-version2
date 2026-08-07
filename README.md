# 黔东南苗族非遗文化

## 项目简介

这是一个专门展示黔东南苗族非物质文化遗产的微信小程序，采用纯前端实现，使用本地Mock数据模拟后端接口。项目聚焦于苗族传统文化，完整实现了苗族非遗项目浏览、传承人介绍、文化活动报名、资讯阅读、收藏管理等核心功能。通过数字化手段传承和弘扬苗族优秀传统文化，适合作为微信小程序开发学习项目或计算机设计参考。

## 技术栈

| 技术       | 版本/说明                |
| ---------- | ------------------------ |
| 开发框架   | 微信小程序原生框架       |
| 基础库版本 | trial (最新试用版)       |
| 开发语言   | JavaScript (ES6+)        |
| 样式语言   | WXSS (微信小程序样式)    |
| 模板语言   | WXML (微信小程序模板)    |
| 数据存储   | 本地Storage持久化        |
| 数据模拟   | Mock Data (本地模拟数据) |

## 项目特点

- **聚焦苗族文化**：专注于黔东南苗族非遗文化的展示与传承
- **纯前端实现**：无需后端服务器，所有数据使用本地Mock模拟
- **数据持久化**：收藏和报名数据使用本地存储，关闭小程序后数据不丢失
- **完整业务流程**：涵盖苗族非遗项目浏览、传承人了解、文化活动报名、资讯阅读等完整流程
- **UI设计精美**：界面风格简洁大方，蓝色主题配色，符合文化类应用调性
- **多媒体支持**：支持图片预览、视频播放等多媒体展示，生动展现苗族文化魅力
- **分享功能**：支持分享到好友和朋友圈，助力苗族文化传播

## 功能模块

### 1. 首页模块 (`pages/index`)

- 轮播图展示精选非遗项目和活动
- 非遗分类入口（传统舞蹈、传统技艺、民间文学、传统美术）
- 精选非遗项目推荐
- 最新活动展示
- 搜索入口（待开发）

### 2. 分类列表模块 (`pages/categoryList`)

- 按分类展示非遗项目列表
- 支持分类筛选
- 点击进入项目详情

### 3. 非遗项目详情模块 (`pages/detail`)

- 展示非遗项目完整信息
- 项目名称、级别、分类
- 项目简介和历史渊源
- 核心技艺介绍
- 多媒体展示（图片、视频）
- 相关传承人列表
- 收藏/取消收藏功能
- 分享到好友/朋友圈
- 图片预览功能

### 4. 传承人列表模块 (`pages/inheritorList`)

- 展示所有黔东南苗族非遗传承人
- 传承人头像、姓名、称号
- 点击进入传承人详情

### 5. 传承人详情模块 (`pages/inheritorDetail`)

- 传承人基本信息（头像、姓名、称号）
- 个人简介
- 所获荣誉
- 传承项目列表
- 相关作品展示（图片、视频）
- 相关文章/报道
- 关注/取消关注功能
- 分享功能
- 留言功能（待开发）

### 6. 活动列表模块 (`pages/activityList`)

- 展示所有非遗相关活动
- 活动封面、标题、时间、地点
- 点击进入活动详情

### 7. 活动详情模块 (`pages/activityDetail`)

- 活动完整信息展示
- 活动标题、时间、地点、主办方
- 活动详细介绍
- 在线报名功能
- 收藏/取消收藏功能
- 分享功能

### 8. 资讯列表模块 (`pages/newsList`)

- 展示非遗相关新闻资讯
- 新闻标题、日期、来源、摘要
- 点击进入资讯详情

### 9. 资讯详情模块 (`pages/newsDetail`)

- 新闻完整内容展示
- 标题、日期、来源
- 正文内容

### 10. 我的模块 (`pages/my`)

- 用户信息展示（头像、昵称）
- 我的收藏入口
- 我的报名入口
- 收藏和报名数量统计

### 11. 我的收藏模块 (`pages/myCollections`)

- 收藏的非遗项目列表
- 收藏的传承人列表
- 收藏的活动列表
- 点击可跳转到对应详情页

### 12. 我的报名模块 (`pages/myRegistrations`)

- 已报名的活动列表
- 活动状态展示
- 点击可跳转到活动详情

## 项目结构

```
feiyi-min/
├── app.js                    # 小程序入口文件，全局数据管理
├── app.json                  # 小程序全局配置（页面路由、TabBar、窗口样式）
├── app.wxss                  # 全局样式文件
├── project.config.json       # 项目配置文件
├── project.private.config.json # 项目私有配置
├── sitemap.json              # 小程序索引配置
├── .prettierrc               # 代码格式化配置
├── images/                   # 图片资源目录
│   ├── tabbar/               # TabBar图标
│   │   ├── home.png          # 首页图标
│   │   ├── home_selected.png # 首页选中图标
│   │   ├── activity.png      # 活动图标
│   │   ├── activity_selected.png # 活动选中图标
│   │   ├── news.png          # 资讯图标
│   │   ├── news_selected.png # 资讯选中图标
│   │   ├── my.png            # 我的图标
│   │   └── my_selected.png   # 我的选中图标
│   ├── category/             # 分类图标
│   │   ├── dance.png         # 传统舞蹈图标（苗族芦笙舞）
│   │   ├── craft.png         # 传统技艺图标（银饰、蜡染、刺绣）
│   │   ├── opera.png         # 民间文学图标（苗族古歌）
│   │   ├── music.png         # 音乐图标
│   │   ├── food.png          # 美食图标（苗族传统美食）
│   │   └── medicine.png      # 医药图标（苗族传统医药）
│   ├── icons/                # 功能图标
│   │   ├── search.png        # 搜索图标
│   │   ├── heart_filled.png  # 收藏已选中
│   │   ├── heart_outline.png # 收藏未选中
│   │   ├── star_filled.png   # 关注已选中
│   │   ├── star_outline.png  # 关注未选中
│   │   ├── share.png         # 分享图标
│   │   ├── location.png      # 位置图标
│   │   ├── time.png          # 时间图标
│   │   ├── organizer.png     # 主办方图标
│   │   ├── history.png       # 历史图标
│   │   ├── arrow_right.png   # 右箭头
│   │   ├── my_collection.png # 我的收藏图标
│   │   └── my_registration.png # 我的报名图标
│   ├── default-avatar.png    # 默认头像
│   ├── placeholder.png       # 占位图
│   ├── b_1.jpg, b_2.jpg      # 轮播图/活动图
│   ├── f_1.jpg ~ f_5.jpg     # 非遗项目封面图
│   ├── g_1.jpg               # 展示图片
│   ├── z_1.jpg, z_2.jpg      # 云锦展示图
│   ├── q_1.jpg               # 其他图片
├── pages/                    # 页面目录
│   ├── index/                # 首页
│   │   ├── index.js
│   │   ├── index.json
│   │   ├── index.wxml
│   │   └── index.wxss
│   ├── categoryList/         # 分类列表页
│   │   ├── categoryList.js
│   │   ├── categoryList.json
│   │   ├── categoryList.wxml
│   │   └── categoryList.wxss
│   ├── detail/               # 非遗项目详情页
│   │   ├── detail.js
│   │   ├── detail.json
│   │   ├── detail.wxml
│   │   └── detail.wxss
│   ├── inheritorList/        # 传承人列表页
│   │   ├── inheritorList.js
│   │   ├── inheritorList.json
│   │   ├── inheritorList.wxml
│   │   └── inheritorList.wxss
│   ├── inheritorDetail/      # 传承人详情页
│   │   ├── inheritorDetail.js
│   │   ├── inheritorDetail.json
│   │   ├── inheritorDetail.wxml
│   │   └── inheritorDetail.wxss
│   ├── activityList/         # 活动列表页
│   │   ├── activityList.js
│   │   ├── activityList.json
│   │   ├── activityList.wxml
│   │   └── activityList.wxss
│   ├── activityDetail/       # 活动详情页
│   │   ├── activityDetail.js
│   │   ├── activityDetail.json
│   │   ├── activityDetail.wxml
│   │   └── activityDetail.wxss
│   ├── newsList/             # 资讯列表页
│   │   ├── newsList.js
│   │   ├── newsList.json
│   │   ├── newsList.wxml
│   │   └── newsList.wxss
│   ├── newsDetail/           # 资讯详情页
│   │   ├── newsDetail.js
│   │   ├── newsDetail.json
│   │   ├── newsDetail.wxml
│   │   └── newsDetail.wxss
│   ├── my/                   # 我的页面
│   │   ├── my.js
│   │   ├── my.json
│   │   ├── my.wxml
│   │   └── my.wxss
│   ├── myCollections/        # 我的收藏页
│   │   ├── myCollections.js
│   │   ├── myCollections.json
│   │   ├── myCollections.wxml
│   │   └── myCollections.wxss
│   └── myRegistrations/      # 我的报名页
│       ├── myRegistrations.js
│       ├── myRegistrations.json
│       ├── myRegistrations.wxml
│       └── myRegistrations.wxss
└── utils/                    # 工具类目录
    └── mockData.js           # Mock数据文件
```

## 数据模型

### 非遗项目数据 (nonHeritageProjects)

```javascript
{
  id: 'nh001',                    // 项目ID
  name: '苗族芦笙舞',             // 项目名称
  category: '传统舞蹈',           // 分类
  level: '国家级',                // 级别：国家级/省级/世界级
  inheritors: ['in001', 'in002'], // 关联传承人ID列表
  coverImage: '/images/f_1.jpg',  // 封面图
  description: '项目简介...',     // 项目描述
  history: '历史渊源...',         // 历史介绍
  techniques: ['踩芦笙', '转芦笙', '抛芦笙', '群体围圈舞'], // 核心技艺列表
  media: [                        // 多媒体资源
    { type: 'video', url: '...' },
    { type: 'image', url: '...' }
  ],
  relatedActivities: ['act001'],  // 关联活动ID列表
  comments: [                     // 评论列表
    { user: '用户名', content: '评论内容', date: '2025-06-01' }
  ]
}
```

### 传承人数据 (inheritors)

```javascript
{
  id: 'in001',                    // 传承人ID
  name: '吴胜明',                 // 姓名
  avatar: '/images/default-avatar.png', // 头像
  title: '苗族芦笙舞国家级黔东南苗族非遗文化人',    // 称号
  bio: '个人简介...',             // 个人简介
  inheritingProjects: ['nh001'], // 传承项目ID列表
  honors: ['国家级黔东南苗族非遗文化人', '贵州省民族文化传承奖'],    // 所获荣誉
  media: [                        // 作品展示
    { type: 'video', url: '...' },
    { type: 'image', url: '...' }
  ],
  articles: [                     // 相关文章
    { id: 'news001', title: '文章标题', date: '2025-05-20' }
  ]
}
```

### 活动数据 (activities)

```javascript
{
  id: 'act001',                   // 活动ID
  title: '黔东南苗族文化节：芦笙舞大赛', // 活动标题
  time: '2025年7月15日-7月20日',  // 活动时间
  location: '凯里市苗族文化广场', // 活动地点
  organizer: '黔东南州文化和旅游局',    // 主办方
  description: '活动详情...',     // 活动描述
  image: '/images/b_1.jpg',       // 活动封面图
  isOnlineRegistration: true,     // 是否支持在线报名
  registrationLink: '',           // 报名链接
  participants: ['user001']       // 已报名用户ID列表
}
```

### 资讯数据 (news)

```javascript
{
  id: 'news001',                  // 资讯ID
  title: '黔东南苗族非遗进校园活动圆满成功', // 标题
  date: '2025-06-10',             // 发布日期
  source: '贵州日报',             // 来源
  summary: '摘要内容...',         // 摘要
  content: '正文内容...'          // 正文
}
```

### 用户收藏数据 (userCollections)

```javascript
{
  projects: ['nh001'],            // 收藏的项目ID列表
  inheritors: ['in001'],          // 关注的传承人ID列表
  activities: ['act001']          // 收藏的活动ID列表
}
```

### 用户报名数据 (userRegistrations)

```javascript
['act001', 'act002']; // 已报名的活动ID列表
```

### 当前用户数据 (currentUser)

```javascript
{
  id: 'user001',                  // 用户ID
  nickname: '苗族文化爱好者',     // 昵称
  avatar: '/images/default-avatar.png' // 头像
}
```

## 核心业务逻辑

### 1. 非遗项目查询

```javascript
// 按分类筛选项目
const filteredProjects = mockData.nonHeritageProjects.filter(
  (p) => p.category === categoryName,
);
```

### 2. 收藏功能

```javascript
// 切换收藏状态
toggleCollect: function() {
  const projectId = this.data.projectId;
  let userCollectionsProjects = mockData.userCollections.projects;

  const index = userCollectionsProjects.indexOf(projectId);
  if (index > -1) {
    userCollectionsProjects.splice(index, 1); // 取消收藏
  } else {
    userCollectionsProjects.push(projectId);  // 添加收藏
  }
}
```

### 3. 活动报名

```javascript
// 报名活动
registerForActivity: function() {
  const activityId = this.data.activityId;
  if (!this.data.hasRegistered) {
    mockData.userRegistrations.push(activityId);
    this.setData({ hasRegistered: true });
  }
}
```

### 4. 关联数据查询

```javascript
// 获取项目的传承人列表
const projectInheritors = mockData.inheritors.filter((inheritor) =>
  foundProject.inheritors.includes(inheritor.id),
);

// 获取传承人的传承项目列表
const inheritingProjects = mockData.nonHeritageProjects.filter((p) =>
  foundInheritor.inheritingProjects.includes(p.id),
);
```

### 5. 苗族分类图标映射

```javascript
// 分类图标配置
const categoryIcons = {
  传统舞蹈: '/images/category/dance.png',
  传统技艺: '/images/category/craft.png',
  民间文学: '/images/category/opera.png',
  传统美术: '/images/category/craft.png',
};
```

## 页面路由配置

```json
{
  "pages": [
    "pages/index/index", // 首页（默认启动页）
    "pages/categoryList/categoryList", // 分类列表
    "pages/detail/detail", // 非遗项目详情
    "pages/inheritorList/inheritorList", // 传承人列表
    "pages/inheritorDetail/inheritorDetail", // 传承人详情
    "pages/activityList/activityList", // 活动列表
    "pages/activityDetail/activityDetail", // 活动详情
    "pages/newsList/newsList", // 资讯列表
    "pages/newsDetail/newsDetail", // 资讯详情
    "pages/my/my", // 我的
    "pages/myCollections/myCollections", // 我的收藏
    "pages/myRegistrations/myRegistrations" // 我的报名
  ]
}
```

## TabBar配置

```json
{
  "tabBar": {
    "color": "#7A7E83",
    "selectedColor": "#007AFF",
    "borderStyle": "black",
    "backgroundColor": "#F8F8F8",
    "list": [
      {
        "pagePath": "pages/index/index",
        "text": "首页"
      },
      {
        "pagePath": "pages/activityList/activityList",
        "text": "活动"
      },
      {
        "pagePath": "pages/newsList/newsList",
        "text": "资讯"
      },
      {
        "pagePath": "pages/my/my",
        "text": "我的"
      }
    ]
  }
}
```

## 运行环境要求

- **微信开发者工具**：建议使用最新稳定版
- **基础库版本**：2.19.0 及以上
- **AppID**：`wx445c1727641eb032`（可替换为自己的AppID）

## 快速开始

### 1. 克隆/下载项目

将项目文件夹下载到本地

### 2. 导入项目

1. 打开微信开发者工具
2. 选择"导入项目"
3. 选择项目目录 `feiyi-min`
4. 填入AppID（可使用测试号或自己的AppID）
5. 点击"导入"

### 3. 运行项目

导入成功后，项目会自动编译运行，可在模拟器中预览效果

### 4. 真机调试

点击工具栏"预览"按钮，扫码在手机上体验

## 预置测试数据

### 非遗项目

| 项目名称         | 分类     | 级别   |
| ---------------- | -------- | ------ |
| 苗族芦笙舞       | 传统舞蹈 | 国家级 |
| 苗族银饰锻制技艺 | 传统技艺 | 国家级 |
| 苗族古歌         | 民间文学 | 世界级 |
| 苗族蜡染技艺     | 传统技艺 | 国家级 |
| 苗族刺绣         | 传统技艺 | 国家级 |

### 传承人

| 姓名   | 称号                                       | 传承项目         |
| ------ | ------------------------------------------ | ---------------- |
| 吴胜明 | 苗族芦笙舞国家级黔东南苗族非遗文化人       | 苗族芦笙舞       |
| 杨秀珍 | 苗族芦笙舞省级黔东南苗族非遗文化人         | 苗族芦笙舞       |
| 潘仕学 | 苗族银饰锻制技艺国家级黔东南苗族非遗文化人 | 苗族银饰锻制技艺 |
| 张金花 | 苗族古歌国家级黔东南苗族非遗文化人         | 苗族古歌         |
| 杨芳   | 苗族蜡染技艺国家级黔东南苗族非遗文化人     | 苗族蜡染技艺     |
| 韦桃花 | 苗族刺绣国家级传承人                       | 苗族刺绣         |

### 活动

| 活动名称                       | 时间                  | 地点                 |
| ------------------------------ | --------------------- | -------------------- |
| 黔东南苗族文化节：芦笙舞大赛   | 2025年7月15日-7月20日 | 凯里市苗族文化广场   |
| 苗族古歌传承班：千年古韵今犹在 | 2025年8月10日         | 台江县苗族文化传习所 |

### 资讯

| 标题                             | 来源           | 日期       |
| -------------------------------- | -------------- | ---------- |
| 黔东南苗族非遗进校园活动圆满成功 | 贵州日报       | 2025-06-10 |
| 黔东南苗族非遗项目保护新进展     | 新华网贵州频道 | 2025-05-25 |

## 界面预览

项目包含演示视频文件 `演示视频.mp4`，可查看完整功能演示。

## 扩展建议

如需进一步完善项目，可考虑以下扩展：

1. **接入真实后端**：将Mock数据替换为真实API接口，对接黔东南文旅数据库
2. **用户登录系统**：接入微信登录，实现真实用户体系
3. **搜索功能**：实现苗族非遗项目、传承人、活动的全局搜索
4. **评论功能**：实现用户评论和互动，促进文化交流
5. **地图功能**：苗族文化活动地点地图展示和导航
6. **消息通知**：活动报名成功、苗族节庆提醒等推送通知
7. **更多苗族文化分类**：扩充分类（苗族美食、苗族医药、苗族建筑等）
8. **VR/AR体验**：增加苗族非遗项目的沉浸式体验功能
9. **在线课程**：苗族传统技艺学习课程（芦笙制作、刺绣技法等）
10. **电商功能**：苗族文创产品、手工艺品购买
11. **多语言支持**：增加苗语语音介绍和字幕
12. **文化地图**：黔东南苗族村寨文化地图导览
13. **传承人直播**：传承人技艺展示直播功能
14. **文化日历**：苗族传统节日和文化活动日历

## 注意事项

1. 本项目为学习演示项目，所有数据均为模拟数据
2. 报名功能为模拟实现，不涉及真实报名
3. 视频链接为外部链接，需要网络环境支持
4. 如需发布上线，请替换为自己的AppID并完善相关资质

## 许可证

本项目仅供学习交流使用，请勿用于商业用途。
---

## 获取完整源码

- 网站：[AI源码](https://www.aiyuanma.vip)
- 本项目详情：[https://www.aiyuanma.vip/posts/feiyi-min-version2](https://www.aiyuanma.vip/posts/feiyi-min-version2)

## 联系方式

- QQ：861077046
- 邮箱：861077046@qq.com

> 本文由 AI源码 自动同步，完整源码与技术支持请访问官网。
