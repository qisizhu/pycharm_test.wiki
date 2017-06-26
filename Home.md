以下数据均存储于92.168.11.187的mysql中<br>
公司信息------company_info<br>
学校信息------school_info<br>
城市信息------city_info<br>

## 1、	公司属性：
### 1）	公司基础信息：
a.	公司全称<br>
b.	企业性质<br>
c.	公司网站<br>
d.	公司所在地<br>
e.	公司规模<br>
f.	公司融资轮次<br>
g.	公司简介<br>
### 2）	公司管理信息：
a.	成员姓名<br>
b.	职位<br>
c.	人物简介<br>
### 3）	公司获投信息：
a.	获投时间<br>
b.	获投轮次<br>
c.	获投金额<br>
d.	投资方<br>
### 4）	公司产品信息：
a.	产品名<br>
b.	产品简介<br>
c.	产品标签<br>
### 5）	公司发展历程：
a.	时间<br>
b.	标题<br>
c.	简介<br>

**公司信息存储结构，以及各字段含义**
```python
"full_name": "" # 公司全称，如：山景科创网络技术（北京）有限公司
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
```
```python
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
```
## 2、	学校属性
a.	学校名称<br>
b.	学校所在地id<br>
c.	学校类型<br>
d.	学校批次<br>
e.	是否教育部直属<br>
f.	是否中央直属<br>
g.	是否985<br>
h.	是否211<br>
i.	是否一本<br>
j.	是否top10<br>

**学校信息存储结构**<br>
```python
+---------------------+-------------+------+-----+-------------------+-----------------------------+
| Field               | Type        | Null | Key | Default           | Extra                       
+---------------------+-------------+------+-----+-------------------+-----------------------------+
| id                  | int(11)     | NO   | PRI | NULL              | auto_increment              
| name                | varchar(50) | NO   |     | NULL              |                             
| location_id         | varchar(50) | YES  |     | NULL              |                             
| category            | varchar(50) | YES  |     | NULL              |                             
| edu_type            | varchar(50) | YES  |     | NULL              |                             
| is_edu_ministry     | tinyint(1)  | YES  |     | NULL              |                             
| is_central_ministry | tinyint(1)  | YES  |     | NULL              |                             
| is_985              | tinyint(1)  | YES  |     | NULL              |                             
| is_211              | tinyint(1)  | YES  |     | NULL              |                             
| is_1st              | tinyint(1)  | YES  |     | NULL              |                             
| is_top_10           | tinyint(1)  | YES  |     | NULL              |                             
| is_self_reform      | tinyint(1)  | YES  |     | NULL              |                             
| modified_time       | timestamp   | NO   |     | CURRENT_TIMESTAMP | on update 
+---------------------+-------------+------+-----+-------------------+-----------------------------+
```
### 3、	城市属性
a.	城市id<br>
b.	城市所属省份<br>
c.	城市名称<br>

城市信息存储结构<br>
```python
+----------+-------------+------+-----+---------+----------------+
| Field    | Type        | Null | Key | Default | Extra          |
+----------+-------------+------+-----+---------+----------------+
| id       | int(11)     | NO   | PRI | NULL    | auto_increment |
| province | varchar(50) | NO   |     | NULL    |                |
| city     | varchar(50) | NO   |     | NULL    |                |
+----------+-------------+------+-----+---------+----------------+
```