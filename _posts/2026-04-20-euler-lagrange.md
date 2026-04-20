---
layout: post
title: "欧拉-拉格朗日方程"
date: 2026-04-20
---

## 基本符号

在分析力学中，我们用以下符号描述系统：

- $q_i$ — 广义坐标（generalized coordinates），$i = 1, 2, \dots, n$
- $\dot{q}_i = \dfrac{dq_i}{dt}$ — 广义速度（generalized velocities）
- $t$ — 时间
- $T$ — 动能（kinetic energy）
- $V$ — 势能（potential energy）
- $L = T - V$ — 拉格朗日量（Lagrangian）
- $S$ — 作用量（action）

## 作用量原理

系统的**作用量**定义为拉格朗日量对时间的积分：

$$S[q] = \int_{t_1}^{t_2} L(q_i,\, \dot{q}_i,\, t)\, dt$$

哈密顿原理（最小作用量原理）指出：物理系统的真实运动轨迹使作用量 $S$ 取驻值，即

$$\delta S = 0$$

## 欧拉-拉格朗日方程

对作用量进行变分，要求 $\delta S = 0$，可以推导出**欧拉-拉格朗日方程**：

$$\frac{\partial L}{\partial q_i} - \frac{d}{dt}\frac{\partial L}{\partial \dot{q}_i} = 0, \quad i = 1, 2, \dots, n$$

这是分析力学的核心方程。对于每个广义坐标 $q_i$，都有一个对应的方程。

## 推导概要

考虑真实路径 $q_i(t)$ 和一个微小偏离 $\delta q_i(t)$，其中边界条件固定：

$$\delta q_i(t_1) = \delta q_i(t_2) = 0$$

对作用量变分：

$$\delta S = \int_{t_1}^{t_2} \left( \frac{\partial L}{\partial q_i} \delta q_i + \frac{\partial L}{\partial \dot{q}_i} \delta \dot{q}_i \right) dt$$

对第二项做分部积分：

$$\int_{t_1}^{t_2} \frac{\partial L}{\partial \dot{q}_i} \delta \dot{q}_i \, dt = \left[ \frac{\partial L}{\partial \dot{q}_i} \delta q_i \right]_{t_1}^{t_2} - \int_{t_1}^{t_2} \frac{d}{dt}\frac{\partial L}{\partial \dot{q}_i} \delta q_i \, dt$$

由边界条件，边界项为零。因此：

$$\delta S = \int_{t_1}^{t_2} \left( \frac{\partial L}{\partial q_i} - \frac{d}{dt}\frac{\partial L}{\partial \dot{q}_i} \right) \delta q_i \, dt = 0$$

由 $\delta q_i$ 的任意性，括号内表达式必须恒为零，得证。

## 简单例子：一维自由粒子

一维自由粒子的拉格朗日量为：

$$L = T - V = \frac{1}{2}m\dot{x}^2$$

代入欧拉-拉格朗日方程：

$$\frac{\partial L}{\partial x} - \frac{d}{dt}\frac{\partial L}{\partial \dot{x}} = 0 - \frac{d}{dt}(m\dot{x}) = -m\ddot{x} = 0$$

结果就是牛顿第二定律 $F = ma$ 在无外力时的形式：$\ddot{x} = 0$，即匀速直线运动。

## 相关概念

- **广义动量**：$p_i = \dfrac{\partial L}{\partial \dot{q}_i}$
- **哈密顿量**：$H = \displaystyle\sum_i p_i \dot{q}_i - L$
- **诺特定理**：若 $L$ 对某变换不变，则存在对应的守恒量
