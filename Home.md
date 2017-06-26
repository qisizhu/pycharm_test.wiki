以下数据均存储于92.168.11.187的mysql中，
公司信息------company_info
学校信息------school_info
城市信息------city_info

# 1、	公司属性：
## 1）	公司基础信息：
a.	公司全称
b.	企业性质
c.	公司网站
d.	公司所在地
e.	公司规模
f.	公司融资轮次
g.	公司简介
**2）	公司管理信息：**
a.	成员姓名
b.	职位
c.	人物简介
**3）	公司获投信息：**
a.	获投时间
b.	获投轮次
c.	获投金额
d.	投资方
**4）	公司产品信息：**
a.	产品名
b.	产品简介
c.	产品标签
**5）	公司发展历程：**
a.	时间
b.	标题
c.	简介

**公司信息存储结构，以及各字段含义**
···python
"full_name": ""             # 公司全称，如：山景科创网络技术（北京）有限公司
"itjuzi_url":               # it桔子网址
"lagou_url":                # 拉钩网址
"liepin_url":               # 猎聘网址
"yinguoshu_url":            # 因果树网址
"zhilian_url":              # 智联招聘网址
"job51_url":                 # 前程无忧网址
"company_property": "",     # 企业性质，如：私营/民营企业
"company_location": "",     # 公司所在地，如：北京
"company_industry": "",     # 行业分类，如：社交网络
"company_scale": "",        # 公司规模，如：2000人以上
"company_investment": "",   # 公司轮次，如：A轮
"company_introduce": ""     # 公司介绍，如：赶集网是一个分类信息和O2O生活服务网站，。。。
···
···python
# list(公司管理信息)
"members_info": [],
# "members_info": {
#     "members_name": “”,         # 公司人员姓名，如：杨浩涌
#     "members_position": “”,     # 公司人员职位，如：CEO
#     "members_introduce": “”     # 公司人员介绍，如：杨浩涌，赶集网创始人。1996年获得天津大学精密仪
# },

# list(公司获投信息)
"investment_info": [],
# "investment_info": {
#     "investment_time": “”,      # 获投时间，如：2016.06
#     "investment_round": “”,     # 获投轮次，如：天使轮
#     "investment_monry": “”,     # 获投金额，如：数百万美元
#     "investment_firm": []       # 投资方，如：创新工场
# },

# list(公司产品信息)
"product_info": [],
# "product_info": {
#     "product_name": “”,        # 产品名称，如：赶集网
#     "product_introduce": “”,   # 产品介绍，如：网站
#     "product_tag": “”           # 产品标签，如：分类信息服务
# },

# list(公司发展历程)
"milestones_info": []
# "milestones_info": {
#     "milestones_time": “”,      # 里程碑时间，如：2014.11
#     "milestones_title": “”,     # 里程碑事件title，如：百度文学正式成立
#     "milestones_introduce": “”  # 里程碑事件介绍，如：
# }
···
# 2、	学校属性
1)	学校名称
2)	学校所在地id
3)	学校类型
4)	学校批次
5)	是否教育部直属
6)	是否中央直属
7)	是否985
8)	是否211
9)	是否一本
10)	是否top10

学校信息存储结构

3、	城市属性
1)	城市id
2)	城市所属省份
3)	城市名称

城市信息存储结构
