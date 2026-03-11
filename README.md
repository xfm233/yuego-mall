# 悦购平台 (Yuego Mall)

## 项目简介
一个基于Spring Cloud微服务架构的B2C电商平台，包含商品管理、购物车、订单、支付等核心模块。

## 技术栈
- **框架**：Spring Boot + Spring Cloud Alibaba
- **注册中心**：Nacos
- **消息队列**：RabbitMQ（延迟队列实现订单超时取消）
- **分布式事务**：Seata AT模式
- **容器化**：Docker Compose（MySQL、Nacos、RabbitMQ）
- **开发环境**：WSL2 + Docker Desktop

## 核心功能
- 商品管理（上下架、库存管理）
- 订单服务（RabbitMQ延迟队列处理超时订单）
- 分布式事务（Seata保障订单与库存一致性）

## 如何运行
用到的一些docker指令
https://blog.csdn.net/m0_62716841/article/details/157577566
1. 使用Docker Compose启动基础设施：
   ```bash
   docker-compose up -d
