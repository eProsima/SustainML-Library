.. _extending_framework:

Maintaining and Extending the Framework
=======================================

The *SustainML Framework* was designed to outlive the project that created it.
It is built from independent modules with defined interfaces, so each part can be maintained, replaced or extended
on its own: to evaluate models on other hardware, to propose other models, or to add new steps to the analysis of a
machine learning problem.

.. _extending_modularity:

A modular framework
-------------------

* **Independent nodes.**
  Each module node is a separate process that does a single task, as described in :ref:`architecture`.
  The nodes only share data through DDS topics with the types of the :ref:`data_model`, so a node can be changed,
  replaced by another implementation, or moved to another machine without changing the others.
* **A small Python API.**
  A module node only implements a callback that receives the inputs of a task and fills its output, and optionally
  a callback that answers configuration requests: the ``sustainml_py`` library hides the DDS communication.
  The page of each node ends with a *Node Template* to start from.
* **Room for new data.**
  Most data types carry an ``extra_data`` field with a JSON object, through which the nodes already exchange data
  that the types do not define (for instance, the model family or the predictions of the FPGA), without changing
  the types.
* **A user interface apart from the rest.**
  The Front-End only talks to the Back-End, through its :ref:`REST API <backend_rest_api>`, so other user interfaces
  can use the same API, as the web front end of WP4 (``sustainml-wp4``) does.
* **Data apart from the code.**
  Most of the knowledge of the framework is in data files and databases that can be updated without changing the code:
  the simulated hardware (``sim_architectures.yaml``), the measurements of the Axelera board (``yolo_models.json``),
  the predictor models of the FPGA, the knowledge graph of models (Neo4j), and the carbon intensities of the
  electricity grids (``carbon_intensities.csv``, regenerated from the latest published data by
  ``sustainml-wp3/update_carbon_intensities.py``).
* **Open and versioned code.**
  The library and the module nodes (``sustainml_lib``, with the WP1, WP2 and WP3 modules in repositories of their own)
  are released under the Apache License 2.0, and the desktop application (``sustainml_framework``) under the GNU
  General Public License 3.0.
  Each repository is versioned and released, the whole framework can be built in a Docker image, and this
  documentation describes every node, data type and request.

The following table shows where to start for the most common extensions:

.. list-table::
   :header-rows: 1

   * - To...
     - Change
     - See
   * - Evaluate models on other hardware
     - The :ref:`hwprovider_node`, or only the file of simulated hardware
     - :ref:`new_hardware`
   * - Propose or evaluate other models
     - The data of the :ref:`mlmodelprovider_node`, or the node itself
     - :ref:`new_models`
   * - Update the carbon intensities of the electricity grids
     - ``carbon_intensities.csv``, with ``update_carbon_intensities.py``
     - :ref:`carbontracker_node`
   * - Pass new information between the nodes
     - The ``extra_data`` of an existing output
     - :ref:`new_node_extra_data`
   * - Add a new step to the analysis of a problem
     - A new module node
     - :ref:`new_node_type`
   * - Build another user interface
     - Nothing: use the REST API of the Back-End
     - :ref:`backend_rest_api`

.. _new_hardware:

Using other hardware
--------------------

The framework is not tied to the hardware it ships with.
For the framework, a hardware is a name that the user chooses in the problem definition, and a way to estimate the
latency, the power and the memory that a machine learning model needs on it.
The energy, the carbon footprint and the results are then computed in the same way for every hardware.

How the hardware is used
^^^^^^^^^^^^^^^^^^^^^^^^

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
^^^^^^^^^^^^^^^^^^^^^^^^^^^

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
^^^^^^^^^^^^^^^^^^^^^^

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
^^^^^^^^^^^^^^^^^^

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
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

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
~~~~~~~~~~~~~~~~~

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
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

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

.. _new_models:

Using other models
------------------

The :ref:`mlmodelprovider_node` (``sustainml-wp1/ml_model_provider_node.py``) decides which models the framework
proposes, and the :ref:`hwprovider_node` evaluates them.
Most of the models come from data files and databases, not from the code, so they can be extended without changing
the nodes:

.. list-table::
   :header-rows: 1

   * - Models
     - Where they come from
     - How to add more
   * - Any Hugging Face model, chosen by the user
     - The Hugging Face search of the Front-End (see :ref:`user_manual_models_hf_analyze`)
     - Nothing to change: the model is downloaded from the Hugging Face Hub by its name and evaluated.
   * - Hugging Face models proposed for a goal
     - The Neo4j knowledge graph and the models index of the WP1 module
     - See :ref:`new_models_graph`.
   * - U-Nets for the FPGA
     - The ONNX files of ``sustainml-wp2/hw_provider_fpga/vendor/sustain_ml_predictor/unet_models``, or of the
       directory set in the ``SUSTAINML_UNET_DIR`` environment variable
     - Put the ONNX files in a directory and set ``SUSTAINML_UNET_DIR`` to it (copy the shipped U-Nets there too
       to keep them).
       They must be in the design space of DFKI's predictor (see :ref:`hwprovider_node`).
   * - YOLO models of the Axelera board
     - ``sustainml-wp2/hw_provider_axelera/yolo_models.json``, with the values measured on the board
     - Load new measurements with ``hw_provider_axelera/import_measurements.py``.

.. _new_models_graph:

Models proposed for a goal
^^^^^^^^^^^^^^^^^^^^^^^^^^

When the user does not choose a model, the :ref:`mlmodelprovider_node` proposes one of the models that the knowledge
graph links to the goal of the problem, as explained in :ref:`mlmodelprovider_node`.
A model can be proposed when:

#. The Neo4j graph has a ``Model`` node with its Hugging Face name in ``name`` (and its number of downloads in
   ``downloads``, by which the models of a goal are ordered), linked to the ``Problem`` node of the goal by a
   ``HAS_PROBLEM`` relationship.
   For instance, with ``cypher-shell``:

   .. code-block:: text

       MERGE (p:Problem {name: "text-classification"})
       MERGE (m:Model {name: "<organization>/<model>"})
       SET m.downloads = <downloads>
       MERGE (m)-[:HAS_PROBLEM]->(p)

#. For the ``summarization``, ``translation`` and ``text-generation`` goals, the model is also in the whitelist of the
   goal, ``WHITELIST`` in ``sustainml-wp1/rdftool/rdfCode.py``.
#. The model is in ``sustainml-wp1/rag/model_metadata.json`` and in the ``models_index.ann`` Annoy index: the i-th
   vector of the index is the embedding of the i-th model of the JSON file, which the node compares with the problem
   embedded with the ``BAAI/bge-large-en`` sentence-transformers model (1024 values).
   The repository does not include the script that built the index, so a new index must keep the order of the JSON
   file and use the same embedding model.

A model of the graph that is not in the index is never proposed, but the user can still choose it in the
**Model selection** list of the goal.
The graph is loaded from the dump files in ``sustainml-wp1/rag/neo4j_backup``: to share a new version of the graph,
dump the ``neo4j`` database again into that folder with ``neo4j-admin database dump``.

Other model families
^^^^^^^^^^^^^^^^^^^^

The model family, the **Type limiter** of the problem definition, is ``Transformers`` or ``CNNs``.
A new family needs changes in three places, which follow it through the task:

* The Front-End: the list of families (``types_input`` in ``src/qml/screens/SmlProblemDefinitionScreen.qml`` of the
  ``sustainml_framework`` repository) and the hardware offered for each family (``filteredHardwareList()``).
* The :ref:`mlmodelprovider_node`, which receives the family in the ``type`` key of the ``extra_data`` of the
  :ref:`mlmodelmetadata_type`, and chooses or lists the models of the family.
* The :ref:`hwprovider_node`, which receives it in the ``model_family`` key of the ``extra_data`` of the
  :ref:`hardware_constraints_type`, and evaluates the models of the family on the chosen hardware
  (see :ref:`new_hardware_branch`).

.. _new_node:

Adding new nodes
----------------

A new need can be covered in three ways, from the lightest to the most complete:

#. Replace an existing node with a node of your own that has the same inputs and outputs, starting from the
   *Node Template* of its page (for the :ref:`hwprovider_node`, see :ref:`new_hardware_node`).
   Nothing else changes.
#. Add the new information to the output of an existing node, in its ``extra_data`` (see
   :ref:`new_node_extra_data`).
#. Add a new type of node, with its own output (see :ref:`new_node_type`).

.. _new_node_extra_data:

New information in an existing node
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The ``extra_data`` field of ``UserInput``, ``MLModelMetadata``, ``AppRequirements``, ``HWConstraints``, ``MLModel``,
``HWResource`` and ``CO2Footprint`` (see :ref:`data_model`) carries a JSON object encoded in UTF-8.
A node can add keys to it, and the nodes that receive that output can read them, without any change in the C++
library, the bindings or the data types.
The :ref:`hwconstraints_node`, for instance, forwards the whole problem definition in its ``extra_data``, and the
:ref:`hwprovider_node` returns the full prediction of the FPGA in its own.

To show the new information in the Front-End, the Back-End must also return it: the results that the
:ref:`orchestrator` gives to the REST API (the ``get_*_task_data()`` methods of
``sustainml-wp5/orchestrator_node/orchestrator_node.py``) only include the ``extra_data`` of the user input and of the
:ref:`carbontracker_node`.
Add it to the method of the node, and read it in the Front-End, which receives the results of each node as JSON.

.. _new_node_type:

A new type of node
^^^^^^^^^^^^^^^^^^

A new type of node runs as one more step of every task, with its own output type and topic.
The orchestrator, the bindings and the Front-End know the six current nodes by their identifiers, so a new node
must be added in every layer of the framework:

.. list-table::
   :header-rows: 1

   * - Layer
     - Changes
   * - Data types (``sustainml_cpp``)
     - * The output type, a ``struct`` with an ``extra_data`` and a ``@key`` ``task_id``, in
         ``include/sustainml_cpp/idl/typesImpl.idl``, and an interface with ``update_configuration()`` for its
         configuration service in ``include/sustainml_cpp/idl/SustainMLService.idl``.
       * The generated code, with ``fastddsgen`` (``utils/scripts/update_types.sh`` regenerates the types, and
         ``utils/instructions/README.md`` explains the wrapper classes of ``include/sustainml_cpp/types/types.hpp``).
   * - Node identifiers and topics (``sustainml_cpp``)
     - * A new identifier in ``NodeID`` (``include/sustainml_cpp/core/Constants.hpp``), before ``MAX``.
       * The name of the node, its topic and the name of its type in ``src/cpp/common/Common.hpp``, and, if other
         nodes take its output as input, the queues of that file.
   * - Node class (``sustainml_cpp``)
     - * A new class in ``include/sustainml_cpp/nodes`` and ``src/cpp/nodes``, written like the existing ones: its
         inputs and output, the topics it subscribes to and publishes, and its callback.
         The inputs decide where the node runs in the task: the library calls the callback once it has received all
         the inputs of a task.
       * Its configuration service, in ``src/cpp/core/GenericServiceNodeImpl.hpp`` and ``src/cpp/core/NodeImpl.cpp``.
   * - Orchestrator (``sustainml_cpp``)
     - The proxy of the node, which stores its output in the task database, in
       ``include/sustainml_cpp/orchestrator/OrchestratorNode.hpp`` (``TaskDB_t``), ``src/cpp/orchestrator``
       (``Helper.hpp``, ``ModuleNodeProxy.hpp`` and ``.cpp``, ``ModuleNodeProxyFactory.hpp``, ``TaskDB.ipp``) and
       ``src/cpp/orchestrator/OrchestratorNode.cpp`` (service client, task data and configuration requests).
   * - Python bindings (``sustainml_swig`` and ``sustainml_py``)
     - * A new ``sustainml_swig/nodes/<Name>Node.i`` file, included in ``sustainml_swig.i``, and the new type in
         ``sustainml_swig/nodes/OrchestratorNode.i``.
       * A new ``sustainml_py/nodes/<Name>Node.py`` wrapper, written like the existing ones.
   * - Node implementation (``sustainml_modules``)
     - The Python script of the node, with its callbacks, in the folder of its work package, and its start command in
       the ``framework_run.sh`` launcher of the ``sustainml_framework`` repository, and for Docker, a container in
       ``docker/docker-compose.yaml`` and its command in ``docker/run.bash``.
   * - Back-End (``sustainml-wp5``)
     - * The new identifier and name of the node in ``orchestrator_node/utils.py``.
       * Its results in ``orchestrator_node/orchestrator_node.py`` (task status, task data, results, saved tasks, and
         the routing of its configuration requests, see :ref:`config_request_routing`), in the ``/results`` endpoint of
         ``backend_node.py``, and in the table of saved tasks of ``orchestrator_node/persistence.py``.
   * - Front-End (``sustainml_framework``)
     - * The name and identifier of the node in ``include/sustainml/Utils.hpp``, its results and status in
         ``src/cpp/Engine.cpp`` and ``include/sustainml/Engine.hpp`` (including the number of nodes that must be ready,
         ``6`` today), and its status and results in the QML screens.

The identifiers are numbers shared by all these layers (for instance, ``9`` asks the ``/results`` endpoint for the
results of every node, see :ref:`node_ids`), so check every place that uses them after adding a node.

``sustainml_cpp/examples/CliModules`` runs C++ versions of the six nodes in a single executable, which publishes a user
input and prints the carbon footprint, and can be used to try a new chain of nodes without the Python nodes or the
orchestrator.

.. _new_hardware_deploy:

Building and running the changes
--------------------------------

The nodes run from the build folder of the workspace (``build/sustainml_modules/lib/sustainml_modules``), not from
the sources, so build the workspace again after any change (see :ref:`installation_framework_build`), and restart
the framework.

``sustainml-wp1``, ``sustainml-wp2`` and ``sustainml-wp3`` are git submodules of ``sustainml_lib``, and when CMake
configures the ``sustainml_modules`` package it runs ``git submodule update --recursive --init``, which checks out
in each of them the commit recorded in ``sustainml_lib``.
Commit the changes in the submodule and record the new commit in ``sustainml_lib``
(``git add sustainml_modules/sustainml_modules/sustainml-wp2`` and commit), so that the build does not go back to the
previous commit.
The Docker image is built the same way, from the ``sustainml_lib`` branch given in the ``sustainml_lib_branch``
build argument (see :ref:`installation_framework_docker_build`).
