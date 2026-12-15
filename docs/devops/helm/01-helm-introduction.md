---
title: Helm 入门
tags:
  - Kubernetes
  - Helm
  - DevOps
---

# Helm 入门

## 1. 什么是 Helm

Helm 是 Kubernetes 的包管理工具。

## 2. 为什么需要 Helm

直接维护大量 Kubernetes YAML 文件，
在复杂项目中会变得困难。

Helm 使用 Chart 将 Kubernetes 资源模板化。

## 3. 基本命令

查看 Helm 版本：

\`\`\`bash
helm version
\`\`\`

查看已安装的 Release：

\`\`\`bash
helm list -A
\`\`\`
