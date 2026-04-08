---
title: "STM32 I2C 总线死锁排查与恢复机制"
date: 2023-10-25T10:00:00+08:00
draft: false
categories: ["Embedded Systems"]
tags: ["STM32", "I2C", "硬件调试"]
summary: "在开发无人机飞控时，遇到 MPU6050 传感器 I2C 总线挂死问题。本文记录了使用示波器抓包分析，并最终通过软件模拟时钟脉冲解决死锁的完整过程。"
---

## 1. 问题背景

在测试 STM32F4 读取 MPU6050 姿态数据时，发现系统运行大约 10 分钟后，I2C 接口无响应，`I2C_CheckEvent()` 函数陷入死循环。

## 2. 硬件波形分析

使用逻辑分析仪抓取 SDA 和 SCL 引脚波形，发现以下异常：
* **SCL (时钟线):** 处于高电平状态。
* **SDA (数据线):** 被拉低（从设备强行拉低）。

> **分析结论：** 这是典型的 I2C 死锁现象。主设备在读取数据过程中被复位或异常中断，而从设备（MPU6050）仍在等待主设备的 ACK，导致死拽着 SDA 线不放。

## 3. 核心解决代码 (软件恢复机制)

为了避免物理重启硬件，我们在初始化 I2C 之前，加入了一段总线检测与恢复代码：

```c
// 模拟产生 9 个时钟脉冲，强制从设备释放 SDA
void I2C_Bus_Recovery(void) {
    GPIO_InitTypeDef GPIO_InitStructure;
    // ... 配置 SDA 和 SCL 为通用推挽输出 ...
    
    for (int i = 0; i < 9; i++) {
        GPIO_SetBits(GPIOB, I2C_SCL_PIN);
        Delay_us(5);
        GPIO_ResetBits(GPIOB, I2C_SCL_PIN);
        Delay_us(5);
    }
    // ... 重新初始化硬件 I2C ...
}