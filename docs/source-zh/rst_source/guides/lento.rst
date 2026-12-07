.. _lento-mode:

RPent-Lento（基于 RUAInfer）
============================

**RPent-Lento** 通过异步闭环观测与多角色规划执行具身任务，其全部在线模型推理服务统一由 `RUAInfer <https://github.com/RLinf/RUAInfer>`_ 基础设施提供（涵盖 ``planner``、``observer``、``grounder`` 与 ``segmenter`` 四个角色）。

.. important::

   RPent-Lento 的模型推理**请使用 RUAInfer 仓库部署**（`https://github.com/RLinf/RUAInfer <https://github.com/RLinf/RUAInfer>`_），不再由 RPent 内部直接耦合多模型 GPU 服务启动逻辑。

1. 使用 RUAInfer 启动推理服务栈
-------------------------------

在 GPU 机器上克隆并启动 **RUAInfer** 中对应的 ``Lento`` 推理栈配置：

.. code-block:: bash

   git clone https://github.com/RLinf/RUAInfer.git
   cd RUAInfer
   pip install -e .

   # 按硬件环境选择对应配置（1× B300 / 8× H100 / 8× A800）
   ruainfer serve --config configs/stacks/lento/b300_1gpu.yaml

启动后将在 ``http://127.0.0.1:8080`` 提供统一的服务发现入口（``GET /v1/ruainfer/manifest``），同时暴露 OpenAI 兼容规划接口与低延迟 Role-RPC 感知接口。

2. 将 RPent-Lento 接入 RUAInfer
-------------------------------

在运行 ``rpent`` 时直接指向 RUAInfer 网关（或分别指定各角色 URL）：

.. code-block:: bash

   # 通过 RUAInfer Manifest 自动发现并连接全部 Lento 角色
   rpent --robot libero --planner stateless --ruainfer-url http://127.0.0.1:8080

   # 或显式指定各角色服务地址（开启异步 Observer 闭环）
   rpent --robot libero --planner stateless --code-api xr3 \
     --model openai-chat:Qwen3.8-27B-coder --base-url http://127.0.0.1:26793/v1 \
     --async-observer --observer-model Qwen3.8-27B-observer --observer-base-url http://127.0.0.1:26793/v1 \
     --pointing-mode molmo --molmo-endpoint http://127.0.0.1:28320 \
     --map --semantic-map-endpoint http://127.0.0.1:29324

关于量化导出、单卡 CUDA MPS 混部与硬件性能详情，请参阅 `RUAInfer 在线文档 <https://rlinf.github.io/RUAInfer/zh/>`_。
