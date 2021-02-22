# Questwer_flu(自建Q&A应用)

## 几个小问题需要解决
 * 如何让A用户分享题目给B（扫码？还是）
 * 后期如何实现多用户同时竞答（在线目前还是难题）

1.简介
> 用户可以自己新建问答，自定义问题和答案，分数由系统计算得出。

2.用户群体
> 家人、情侣和朋友（类似测验）

3.开发相关
> IDE(Android Studio)、Flutter框架、插件GetX、后端支持（LeandCloud）

4.页面
* 欢迎页面：简单提示，用户输入昵称，不需要显式登陆。
* 首页：预设两三套题，使用List展示，用户可以添加新题库，本地保存。
* 新建题库：完全自定义题目和答案，一题一分，不支持权重计算。
* 作答页面：限制时间作答，提示用户超时，显示下一题，显示分数。
* Jonty补充：


5.结构体示例：
> 题库：
* Key type des
* id num 唯一标识
* name String 名称；如："New Question List"
* owner String 题库所有者；如：“gino”
* description String 描述；如:"我对音乐的喜爱程度"
* create_time（自动生成） String 创建时间，如：“2021-2-1 12:13 ”
* share String 是否分享；如：“False”
* shareId String 被分享者id或昵称 ；如：“zoro”，默认空。
* question_list(已删除) List<question> 题目列表:如下表题目

> 题目：
key Type des
* id num 唯一标识
* creator String 创建者；如：“zoro”
* ownedQB String 所属题库；如：“New Question List”
* title String 标题；问题名称,如：我最喜欢的颜色是什么？
* sub_title String 副标题，补充描述；如：连这个都错你就死定了。
* difficulty int  题目难易程度，用于给分；1：容易2：简单3：4：5：
* answer List<String> 答案
* correct_answer String 正确答案