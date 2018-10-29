# 总述 #
所有和数据库相关的改动记录在此。若改动了某张表中的数据格式，需要改动的地方有：
1. 本地mysql内数据库的改动（为本地测试做准备）
2. android端对应bean的改动
3. 后端代码对应bean的改动
4. 后端代码hibernate配置文件的改动
5. 服务器端数据库的改动（此步基本由yihan完成）
6. 服务器端hibernate配置文件的改动（此步基本由yihan完成）
修改时格式为：数据库逻辑上具体做出的修改、上面实际改动已经完成的步骤、最后修改时的日期

# notification
``` 
create table notification(
    id varchar(30) primary key,
    title varchar(30),
    content varchar(30),
    img_url varchar(80)
);
```
## Finished
123456 2018/9/21

## 添加res_url字段
```
alter table notification add res_url varchar(80);
```
## Finished
1235
## 添加time字段
```
alter table notification add time varchar(30);
```
## Finished
1235

# user
```
create table user(
	user_id varchar(40) primary key,
	user_name varchar(40),
	password varchar(20)
);
```
## Finished
123456

## 添加imgUrl favorite字段
```
alter table user add img_url varchar(80);
alter table user add favorite varchar(80);
```
## Finished
1235