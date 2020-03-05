一、简单题
1、Mybatis动态sql是做什么的？都有哪些动态sql？简述一下动态sql的执行原理？
答：动态sql是在当业务逻辑较复杂时，编写的sql可以动态执行某些条件语句，将sql语句的优化在代码层执行，提高访问数据库的性能。
  有六种动态sql标签:if,where,foreach,trim,set,choose。
  执行原理：通过XMLMapperBuilder解析mapper映射文件，获取到mapper文件节点