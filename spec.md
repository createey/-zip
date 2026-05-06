# 紫薇斗数算命软件 - Product Requirement Document

## Overview
- **Summary**: 一个基于纯HTML/CSS/JavaScript的紫薇斗数算命小软件，提供基本排盘、星曜展示和简单解读功能。
- **Purpose**: 为用户提供一个简单易用、无需安装依赖的紫薇斗数排盘工具，帮助用户了解紫薇斗数的基本概念。
- **Target Users**: 对中国传统文化和命理感兴趣的普通用户，希望快速了解紫薇斗数排盘的初学者。

## Goals
- 提供简洁的输入界面，收集必要的用户信息
- 实现基本的紫薇斗数排盘算法
- 直观展示十二宫和星曜分布
- 提供简单易懂的星曜解读
- 确保软件可以直接在浏览器中运行，无需任何依赖

## Non-Goals (Out of Scope)
- 不实现复杂的专业级排盘算法（如真太阳时、高精度星曜位置计算）
- 不提供详细的运势预测
- 不实现用户数据持久化
- 不添加社交分享功能
- 不开发移动端App版本

## Background & Context
- 紫薇斗数是中国传统命理学的重要组成部分
- 当前市面上的排盘软件要么过于复杂，要么需要安装
- 纯前端技术栈可以实现一个轻量级、易于使用的版本
- 简化的排盘逻辑适合初学者理解和使用

## Functional Requirements
- **FR-1**: 用户可以输入姓名、出生日期（年月日）、性别
- **FR-2**: 系统可以根据输入信息生成基本的紫薇斗数排盘
- **FR-3**: 系统展示十二宫位及其对应的星曜
- **FR-4**: 系统提供星曜的基本含义解读
- **FR-5**: 用户可以重新输入信息生成新的排盘

## Non-Functional Requirements
- **NFR-1**: 页面加载时间 < 2秒
- **NFR-2**: 界面响应流畅，交互无明显延迟
- **NFR-3**: 代码结构清晰，便于后续修改和扩展
- **NFR-4**: 兼容主流现代浏览器（Chrome、Firefox、Safari、Edge）

## Constraints
- **Technical**: 必须使用纯HTML5、CSS3、原生JavaScript，不允许使用任何框架或库
- **Business**: 项目需在短时间内完成并可直接使用
- **Dependencies**: 无外部依赖，所有功能需自行实现

## Assumptions
- 用户对紫薇斗数有基本了解
- 输入的出生日期为公历
- 排盘算法采用简化版本，适合演示和学习用途
- 用户使用现代浏览器访问

## Acceptance Criteria

### AC-1: 用户输入表单完整可用
- **Given**: 用户打开应用首页
- **When**: 用户看到输入界面
- **Then**: 界面包含姓名、年、月、日、性别输入框，以及提交按钮
- **Verification**: `human-judgment`
- **Notes**: 表单应布局清晰，易于填写

### AC-2: 表单验证正常工作
- **Given**: 用户在输入表单中
- **When**: 用户尝试提交空值或无效日期
- **Then**: 系统显示友好的错误提示，不进行排盘
- **Verification**: `programmatic`

### AC-3: 排盘功能正常生成结果
- **Given**: 用户填写了有效的信息并提交
- **When**: 系统处理排盘
- **Then**: 页面展示完整的十二宫排盘图，每个宫位有对应的星曜
- **Verification**: `programmatic`

### AC-4: 十二宫展示清晰直观
- **Given**: 排盘完成
- **When**: 用户查看排盘结果
- **Then**: 十二宫以圆形或放射状布局展示，宫位名称清晰可见
- **Verification**: `human-judgment`

### AC-5: 星曜解读展示正确
- **Given**: 排盘完成
- **When**: 用户查看星曜
- **Then**: 主要星曜旁有基本含义说明
- **Verification**: `human-judgment`

### AC-6: 重新排盘功能可用
- **Given**: 用户已查看排盘结果
- **When**: 用户点击重新输入按钮
- **Then**: 回到输入界面，可以填写新的信息
- **Verification**: `programmatic`

### AC-7: 软件无需依赖可直接运行
- **Given**: 用户获取了项目文件
- **When**: 用户在浏览器中直接打开index.html
- **Then**: 所有功能正常工作
- **Verification**: `programmatic`

## Open Questions
- [ ] 是否需要支持农历日期输入？
- [ ] 是否需要添加保存排盘结果为图片的功能？
