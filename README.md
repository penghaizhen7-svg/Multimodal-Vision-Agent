Multimodal Vision Agent
***项目简介***
基于本地多模态视觉模型与深度学习图像增强模型，
构建集图像内容理解、图像质量分析、低照度图像增强
及可视化交互于一体的智能图像处理系统。
           用户输入图像
                ↓
          Gradio Web UI
                ↓
         图像处理功能模块
        ↙       ↓       ↘
   VLM API   图像分析   M2模型推理
        ↘       ↓       ↙
            结果反馈
***核心功能***

- 本地多模态视觉模型部署与 API 调用
- 图像质量分析与评价
- 自研低照度图像增强模型部署
- 模型推理计算图精简与优化
- CPU 环境下的单张及批量图像推理
- Gradio Web 可视化交互界面
- 增强结果展示、耗时统计及文件导出

***项目展示

***UI 可视化界面

![UI Demo](assets/ui_demo.png)

***低照度图像增强效果

![Enhancement Results](assets/enhancement_demo.png)

***批量图像处理

![Batch Processing](assets/batch_demo.png)

***项目演示视频
[点击观看项目演示视频](demo/demo.mp4)

***后续开发计划

- [ ] 多模态自然语言交互集成
- [ ] FastAPI 模型服务封装
- [ ] LangGraph Agent 工作流
- [ ] 自动任务规划与工具调用
&&知识产权说明
本仓库仅用于项目展示与技术交流。
为保护科研成果，不公开私有模型结构、
训练权重、实验配置及科研数据。
