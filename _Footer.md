# obdiag 概述

OceanBase 数据库是原生分布式数据库系统，故障根因分析通常是比较繁琐的，因为涉及的因素可能有很多，如机器环境、配置参数、运行负载等等。专家在排查问题的时候需要获取大量的信息来分析故障，如何高效的采集和分析故障场景下分散在各个节点的信息，便是 OceanBase 敏捷诊断工具(OceanBase Diagnostic Tool) 简称 obdiag，需要解决的问题。obdiag代码完全开源，详细信息请参见 [GitHub代码仓库](https://github.com/oceanbase/obdiag)

## 什么是 obdiag

 obdiag 是一款适用于 OceanBase 的黑屏诊断工具，obdiag 现有功能包含了对于 OceanBase 日志、SQL Audit 以及 OceanBase 进程堆栈等信息进行的扫描、收集和分析，可以在 OceanBase 集群不同的部署模式下（OCP，OBD 或用户根据文档手工部署）实现一键执行，完成诊断信息的收集和分析。

## obdiag 功能特点

* obdiag 具有以下功能特点：

  * 部署简单：提供 RPM 包和 OBD 上部署的模式，均可一键部署安装，可以选择部署到任意一台能连接到集群各个节点的上，并不局限于 OBServer 节点。

  * 集中式收集：obdiag 程序单点部署，无需每台服务器部署，使用的时候只需要在部署机器上执行收集、巡检或分析命令即可。
  * 简单易用：一条命令搞定安装，一键集群巡检、一键信息收集、一键诊断分析、一键根因分析等功能全部可以通过一条命令搞定，简单易用。
  * 完全开源：obdiag 是 python 代码开发的，源代码100%开源，详细信息请参见 [GitHub代码仓库](https://github.com/oceanbase/obdiag)
  * 高度可扩展：obdiag 的一键巡检功能、一键场景化信息收集功能、一键根因分析功能都是插件化的，用户可自行低成本的添加场景来定制化诊断的场景。
