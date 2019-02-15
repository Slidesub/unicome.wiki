# Core
## The IoC container
org.springframework.beans VS. org.spring.framework.context
BeanFactory VS. ApplicatonContext
BeanFactory提供基本的配置以及基础方法，ApplicationContext是BeanFactory的超集，提供更多的支持。

## Overview
ApplicationContext interface represents the Spring IoC container, it's responsible for instantiating, configuring and assesmbling beans. 负责实例化、配置以及组装bean. ApplicationContext通过读取配置元数据，获取有关对象实例化、配置以及装配的指令.

ClassPathXmlApplicationContext
FileSystemXmlApplicationContext
