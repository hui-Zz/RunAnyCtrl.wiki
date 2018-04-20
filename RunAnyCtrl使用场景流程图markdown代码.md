```flow
st=>start: 运行RunAnyCtrl

c_network=>condition: 是否有网络
o_time=>operation: 通过规则[当前时间]、[网络节假日API]判断
c_time_work=>condition: 是否工作时间?
s_work_st=>subroutine: 打开新闻网站、工作软件、微信等

o_cp=>operation: 通过规则[电脑名]、[用户名]、[IP]等条件
c_work_home=>condition: 公司电脑 or 家中电脑?
s_work=>subroutine: 运行TIM等公司电脑特有软件
s_home=>subroutine: 运行QQ、打开视频网站等

e=>end

st->c_network->o_time->c_time_work
c_network(yes)->o_time
c_network(no)->e

c_time_work(yes)->s_work_st
c_time_work(no)->o_cp->c_work_home->e

c_work_home(yes,right)->s_work
c_work_home(no)->s_home

```