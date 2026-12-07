.. _lento-mode:

RPent-Lento (with RUAInfer)
===========================

**RPent-Lento** runs asynchronous closed-loop perception and planning on top of `RUAInfer <https://github.com/RLinf/RUAInfer>`_, which provides the dedicated multi-role inference serving infrastructure for all online models (``planner``, ``observer``, ``grounder``, and ``segmenter``).

.. important::

   Model inference for RPent-Lento **must be served via RUAInfer** (`https://github.com/RLinf/RUAInfer <https://github.com/RLinf/RUAInfer>`_), rather than standalone single-model scripts inside RPent.

1. Start Inference Services with RUAInfer
-----------------------------------------

Clone and launch a ``Lento`` stack profile from **RUAInfer** on your GPU server:

.. code-block:: bash

   git clone https://github.com/RLinf/RUAInfer.git
   cd RUAInfer
   pip install -e .

   # Choose the profile matching your hardware (1x B300 / 8x H100 / 8x A800)
   ruainfer serve --config configs/stacks/lento/b300_1gpu.yaml

This exposes a unified discovery gateway at ``http://127.0.0.1:8080`` (``GET /v1/ruainfer/manifest``) covering the OpenAI-compatible ``planner`` / ``observer`` endpoints and low-latency Role-RPC ``grounder`` / ``segmenter`` endpoints.

2. Connect RPent-Lento to RUAInfer
----------------------------------

Point ``rpent`` at the running RUAInfer gateway (or supply explicit per-role URLs):

.. code-block:: bash

   # Auto-discover all Lento roles from the RUAInfer manifest gateway
   rpent --robot libero --planner stateless --ruainfer-url http://127.0.0.1:8080

   # Or connect per-role URLs explicitly (with --async-observer enabled)
   rpent --robot libero --planner stateless --code-api xr3 \
     --model openai-chat:Qwen3.8-27B-coder --base-url http://127.0.0.1:26793/v1 \
     --async-observer --observer-model Qwen3.8-27B-observer --observer-base-url http://127.0.0.1:26793/v1 \
     --pointing-mode molmo --molmo-endpoint http://127.0.0.1:28320 \
     --map --semantic-map-endpoint http://127.0.0.1:29324

See the `RUAInfer documentation <https://rlinf.github.io/RUAInfer/en/>`_ for hardware profiles, quantization, CUDA MPS co-location, and SDK usage.
