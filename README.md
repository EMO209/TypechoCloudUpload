# 速纳云盘文件上传插件 (SnPanUpload)

![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)

速纳云盘文件上传插件是一个为Typecho博客系统设计的第三方插件，它集成了速纳云盘的API接口，允许用户直接从Typecho后台上传文件到速纳云盘。

## 功能特性

- 无缝集成到Typecho后台
- 支持文件上传到速纳云盘
- 可配置默认文件夹ID
- 自动将上传的文件链接插入到文章编辑器中
- 支持多种文件类型（图片、视频、音频、文档等）的智能处理
- 友好的用户界面和上传进度显示

## 安装方法

1. 下载插件文件
2. 将插件文件夹重命名为`SnPanUpload`
3. 将文件夹上传到Typecho的`usr/plugins/`目录
4. 在Typecho后台的插件管理页面激活插件

## 配置说明

激活插件后，需要进行以下配置：

1. 注册速纳云盘账号并获取API AID和KEY：[注册链接](https://snpan.com?a=34)
2. 在插件设置页面填写API AID和KEY
3. （可选）设置默认文件夹ID，留空则上传到根目录
4. （一般无需修改）API基础地址，默认为`https://api.snpan.com/opapi`

## 使用方法

1. 在文章编辑页面，点击右侧的"速纳云盘文件上传"按钮
2. 在弹出的上传窗口中，首先验证授权信息
3. （可选）输入文件夹ID以指定上传目录
4. 获取上传地址
5. 选择要上传的文件
6. 点击"开始上传"按钮
7. 上传完成后，文件链接会自动插入到文章编辑器中

## 支持的文件类型

- 图片文件：jpg, jpeg, png, gif, bmp, webp
- 视频文件：mp4, webm, ogg, mov
- 音频文件：mp3, wav, ogg, flac
- 文档文件：pdf, doc, docx, xls, xlsx, ppt, pptx
- 压缩文件：zip, rar, 7z, tar, gz

## 许可证

本插件采用Apache许可证2.0发布。

版权所有 (c) 小渡API

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

## 联系方式

- 官网：https://api.dwo.cc
- 速纳云盘注册：https://snpan.com?a=34