.. _new_hardware:

Using other hardware
====================

The framework is not tied to the hardware it ships with.
For the framework, a hardware is a name that the user chooses in the problem definition, and a way to estimate the
latency, the power and the memory that a machine learning model needs on it.
The energy, the carbon footprint and the results are then computed in the same way for every hardware.

How the hardware is used
------------------------

#. When the :ref:`hwprovider_node` is ready, the Front-End sends it the ``hardwares`` configuration request and fills
   the **Required hardware** list with the names it returns.
#. The user chooses one of them in the problem definition, and the :ref:`hwconstraints_node` passes the name, without
   checking it, in the ``hardware_required`` field of the :ref:`hardware_constraints_type`.
#. The :ref:`mlmodelprovider_node` proposes a model.
   For ``Transformers``, it is a Hugging Face model of the knowledge graph, whatever the hardware.
#. The :ref:`hwprovider_node` evaluates that model on the chosen hardware: the latency of one inference, the power
   that the model draws and its memory footprint.
#. The :ref:`carbontracker_node` computes the energy of one inference as power x latency, and the carbon footprint as
   that energy x the carbon intensity of the electricity grid of the chosen location.

For ``Transformers``, the :ref:`hwprovider_node` is the only part of the framework that depends on the hardware: it
lists the hardware and evaluates the models on it.
For ``CNNs``, the Front-End and the :ref:`mlmodelprovider_node` also depend on it, because each board has its own
models (see :ref:`new_hardware_cnns`).

.. _new_hardware_outputs:

What the evaluation returns
---------------------------

However the evaluation is done, it fills these fields of the :ref:`hardware_resource_type`:

.. list-table::
   :header-rows: 1

   * - Field
     - Content
   * - ``hw_description``
     - The name of the hardware, as returned for the ``hardwares`` request, or ``Error`` when the model could not be
       evaluated (the Front-End then shows an error dialog).
   * - ``latency``
     - Latency of one inference of the model on the hardware, in **hours**.
   * - ``power_consumption``
     - Power that the model draws on the hardware while it runs, in W, without the idle power of the hardware.
   * - ``memory_footprint_of_ml_model``
     - Memory footprint of the model, in MB.
   * - ``max_hw_memory_footprint``
     - The ``max_memory_footprint`` of the :ref:`hardware_constraints_type`, in MB (``0`` means no limit).
   * - ``extra_data``
     - Optional JSON object with any other data of the evaluation, and ``{"error": "<message>"}`` when it fails.

The power leaves out the idle power of the hardware, as for all the hardware the framework ships with, so that power x
latency is the energy of the work of the model, and the results on different hardware can be compared.

When the latency is ``0``, the :ref:`carbontracker_node` does not compute the carbon footprint and reports an error.
When the model is a Hugging Face model and the power is ``0``, the :ref:`carbontracker_node` measures instead the
energy of the machine that runs it with CarbonTracker, which is not comparable with the other results.

Ways to add a hardware
----------------------

Choose the way from what is known about the hardware:

.. list-table::
   :header-rows: 1

   * - What is known about the hardware
     - Way
     - What changes
   * - Its bandwidths, compute throughput and energy per bit and per TFLOP, to evaluate ``Transformers``
     - :ref:`new_hardware_simulated`
     - One entry in a YAML file, no code
   * - Measurements of a set of models on it, or a model that predicts their latency and energy
     - :ref:`new_hardware_branch`
     - A package with the data or the predictor, and a branch in the :ref:`hwprovider_node`
   * - An evaluation that must run on another machine, such as the one the hardware is attached to, or that replaces
       the evaluations of the framework
     - :ref:`new_hardware_node`
     - A node of your own in place of the :ref:`hwprovider_node`

.. _new_hardware_simulated:

Simulated hardware
------------------

The :ref:`hwprovider_node` evaluates Hugging Face models with the UPMEM LLM simulator
(``sustainml-wp2/upmem_llm_framework``), which reads the hardware it can simulate from
``upmem_llm_framework/sim_architectures.yaml``.
The node lists every hardware of this file in its reply to the ``hardwares`` request, so a new entry in the file is
enough to evaluate ``Transformers`` on a new hardware:

.. code-block:: yaml

    My_accelerator:
        host_to_device_bw_GBs: <GB/s>
        host_to_device_pj_per_bit: <pJ>
        device_to_host_bw_GBs: <GB/s>
        device_to_host_pj_per_bit: <pJ>
        mem_bw_GBs: <GB/s>
        mem_pj_per_bit: <pJ>
        tflops: <TFLOPS>
        pj_per_tflop: <pJ>

The simulator checks the file against ``upmem_llm_framework/architectures_schema.json``, which defines these keys:

.. list-table::
   :header-rows: 1

   * - Key
     - Meaning
   * - ``host_to_device_bw_GBs``, ``device_to_host_bw_GBs``
     - Bandwidth from the host to the device and back, in GB/s
   * - ``host_to_device_pj_per_bit``, ``device_to_host_pj_per_bit``
     - Energy per bit of these transfers, in pJ
   * - ``mem_bw_GBs``
     - Memory bandwidth, in GB/s
   * - ``mem_pj_per_bit``
     - Memory energy per bit, in pJ
   * - ``tflops``
     - Compute throughput, in TFLOPS
   * - ``pj_per_tflop``
     - Energy per TFLOP, in pJ
   * - ``tflops_int4`` (optional)
     - Compute throughput for INT4, in TFLOPS
   * - ``softmax_ns_per_element``, ``SiLU_ns_per_element``, ``RMSNorm_ns_per_element`` (optional)
     - Latency per element of these functions, in ns

The name of the entry is the name shown in the Front-End, which offers it for ``Transformers``.
Use only letters, digits and underscores in it, like the other entries: the simulator replaces ``-`` with ``_`` in
the name of the hardware before looking it up in the file.
Take the values from the datasheet of the hardware, and write their source in a comment next to them.

The simulator reads the file once, when it evaluates its first model, so restart the framework after changing it
(see :ref:`new_hardware_deploy`).

.. _new_hardware_branch:

New evaluation in the HW Resources Provider node
------------------------------------------------

The :ref:`hwprovider_node` (``sustainml-wp2/hw_resources_provider_node.py``) lists its hardware in
``configuration_callback()``, and chooses how to evaluate a model in ``task_callback()``, with one branch per kind
of hardware.
The FPGA and the Axelera board were added this way, each with a package of its own in ``sustainml-wp2``:

* ``hw_provider_fpga``: a predictor, DFKI's predictor models, which estimates the latency and the energy of a U-Net
  from its ONNX file.
* ``hw_provider_axelera``: the measurements of a fixed set of models on the board (``yolo_models.json``), with the
  source of each value.

To add a hardware in the same way:

#. Put the data and the code of the hardware in a package of its own in ``sustainml-wp2``, with a function that
   returns the latency and the power of a model on it.
   Keep the source of every value with the package (datasheet, measurement setup, version of the predictor), so that
   others can check and update them.
#. Add the name of the hardware to the list returned for the ``hardwares`` request in ``configuration_callback()``.
   The name must not contain commas: the Front-End splits the reply at ``,`` followed by a space, and puts commas
   between the hardware and the other arguments of its requests for the models of a ``CNNs`` board.
#. Add a branch for the hardware in ``task_callback()``, before the final ``else``: a hardware that no branch handles
   is evaluated with the UPMEM LLM simulator, which fails with ``Architecture <name> not found in
   sim_architectures.yaml``.
   The branch receives the name of the model in ``ml_model.model()`` (for ``Transformers``, a Hugging Face model, which
   ``load_any_model()`` of the node can load) and the path of its ONNX file in ``model_path``, when it has one.
#. In the branch, set ``latency`` (in hours) and ``power_consumption`` (in W), and let the callback go on: its last
   lines fill ``hw_description``, the memory footprint of the model (from its ONNX file or its Hugging Face
   configuration, with ``model_memory.py``) and ``max_hw_memory_footprint``, as for the other hardware.
   On a failure, set ``hw_description`` to ``Error``, the latency and the power to ``0``, and an ``error`` key in
   ``extra_data``, and return.

For example, with ``my_board`` as the package of the new hardware:

.. code-block:: python

    import my_board

    MY_BOARD = "My board"

    # In configuration_callback(), for the "hardwares" request
    hardware_names = sorted(upmem_devices.keys()) + sorted(axelera_devices.keys()) + [FPGA_HW, MY_BOARD]

    # In task_callback(), before the final else (UPMEM LLM simulator)
    elif hw_selected == MY_BOARD:
        try:
            latency_s, power_w = my_board.evaluate(ml_model.model(), model_path)
            latency = latency_s / 3600.0  # The Carbon Footprint node expects hours
            power_consumption = power_w
        except Exception as e:
            hw.hw_description("Error")
            hw.latency(0.0)
            hw.power_consumption(0.0)
            hw.extra_data(json.dumps({"error": f"Failed to evaluate the model on {MY_BOARD}: {e}"}).encode("utf-8"))
            return

A hardware added this way is offered in the Front-End for ``Transformers``.

.. _new_hardware_cnns:

Hardware for CNNs
^^^^^^^^^^^^^^^^^

For ``CNNs``, the hardware also decides which models can be chosen: the U-Nets of DFKI's predictor on the FPGA, and
the YOLO models measured on the Axelera board.
This is coded for these two boards in:

* the Front-End (``src/qml/screens/SmlProblemDefinitionScreen.qml`` of the ``sustainml_framework`` repository), which
  offers only these two boards for ``CNNs`` (``filteredHardwareList()``) and asks for the models of the chosen one;
* the :ref:`mlmodelprovider_node` (``sustainml-wp1/ml_model_provider_node.py``), which lists the models of each board
  for the ``model_from_goal`` request, and picks or checks the model of a task in ``task_callback()``.

A board for ``CNNs`` needs the same changes in these two places, following the FPGA (models given as ONNX files, in
``model_path``) or the Axelera board (models of a catalogue, given by name).

.. _new_hardware_node:

A HW Resources Provider node of your own
----------------------------------------

The nodes communicate through DDS, so the :ref:`hwprovider_node` can be replaced by a node of your own, which can also
run on another machine, such as the one the hardware is attached to.
The :ref:`hwprovider_node` page gives a template of this node, built on ``sustainml_py``, with a single
``evaluate()`` function to implement.

The node must:

* answer the ``hardwares`` configuration request with the names of its hardware, since the Front-End only lists the
  hardware returned by this request;
* fill the :ref:`hardware_resource_type` as described in :ref:`new_hardware_outputs`;
* join the DDS domain of the other nodes (``0``, or the one set in the ``SUSTAINML_DOMAIN_ID`` environment variable);
* start after the Back-End, so that the orchestrator receives the status the node publishes when it becomes ready;
* run in place of ``hw_resources_provider_node.py``: start the nodes as in :ref:`installation_library_run` without
  it, or comment out the ``hw_resources`` container in ``docker-compose.yaml``.

A node of your own replaces all the evaluations of the :ref:`hwprovider_node` (the UPMEM LLM simulator, the FPGA and the
Axelera board).
To keep them, add the hardware to the :ref:`hwprovider_node` instead (see :ref:`new_hardware_branch`).
