# wx_cosplay
这是一个ai小程序开发小程序demo，是一个前端后端与数据库全流通的全栈demo，其主要使用vscode与trae和微信小程序助手开发，本系统采用微信小程序原生框架进行开发，前端使用 WXML、WXSS 和 TypeScript 技术栈， 后端依托微信云开发平台实现数据存储和用户认证。系统主要功能包括：活动发布与管理、活 动分类浏览与筛选、在线报名与签到、好友系统与即时通讯、个人中心与活动状态追踪等。其 中，活动状态自动判定功能通过时间戳比较算法，实现了活动状态的实时更新；好友推荐算法 基于用户兴趣标签进行匹配，提高了社交效率。 系统经过功能测试和性能测试，各项功能运行稳定，界面响应流畅，能够满足COS 活动场景下的用户需求。该平台为二次元文化社区的建设提供了新的技术方案，具有较好的应用前景
本项目适用与学习使用ai开发的同学，内部代码没有使用性能工具测试，仅提供思路与ai开发prompt提示词工程的学习，如需要沟通与互相学习可以评论我会回复大家，将我的学习文档和对应视频免费发放给大家
这里给大家提供一些项目的内容！！！
本系统面向 COS 爱好者和活动组织者，主要功能需求如下：
（1）用户管理：用户注册登录、个人信息管理、兴趣标签设置。
（2）活动管理：活动发布、活动编辑、活动删除、活动状态管理。
（3）活动浏览：活动列表展示、分类筛选、关键词搜索、活动详情查看。
（4）报名系统：在线报名、报名取消、报名状态查询、签到功能。
（5）社交系统：好友添加、好友列表、即时通讯、好友推荐。
（6）通知系统：活动提醒、报名通知、系统消息推送。
<img width="699" height="1188" alt="image" src="https://github.com/user-attachments/assets/f026298c-8ee2-495e-b670-4f34c0cf2591" />
<img width="738" height="489" alt="image" src="https://github.com/user-attachments/assets/e3e9e6ec-0532-4aee-b86f-086fc4e2302b" />
<img width="1377" height="603" alt="image" src="https://github.com/user-attachments/assets/d953e1f5-cf3d-439f-bfe3-e50a6d0fc6a6" />
本系统选择微信小程序原生框架进行开发，主要基于以下考虑：
开发框架选择
（1）性能优势：原生框架无需额外运行时，性能最优。
（2）生态完善：微信官方提供完整的开发工具、文档和组件库。
（3）云开发支持：微信云开发平台提供数据库、存储、云函数等后端服务，无需搭建独立服务器。
前端技术栈
（1）WXML：微信小程序标记语言，用于构建页面结构。
（2）WXSS：微信小程序样式语言，用于页面样式设计。
（3）TypeScript：JavaScript的超集，提供静态类型检查，提高代码质量。
后端技术方案
采用微信云开发（CloudBase）作为后端服务方案：
（1）云数据库：NoSQL数据库，存储用户数据、活动数据、消息数据等。
（2）云存储：存储用户头像、活动图片等静态资源。
（3）云函数：运行后端业务逻辑，如数据处理、权限验证等。
方案对比分析
<img width="735" height="255" alt="image" src="https://github.com/user-attachments/assets/4eef63a4-19f1-4fa2-9231-71f51b5da95b" />
数据交互与逻辑
<img width="2211" height="651" alt="image" src="https://github.com/user-attachments/assets/1bebecc0-d99e-4725-81db-e813242aeada" />
微信设备测试
<img width="666" height="1272" alt="image" src="https://github.com/user-attachments/assets/d51e6d59-66ae-4be0-a0ab-e38e9bfcc27d" />

