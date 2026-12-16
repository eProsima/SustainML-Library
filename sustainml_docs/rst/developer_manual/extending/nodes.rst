.. _new_node:

Adding new nodes
================

A new need can be covered in three ways, from the lightest to the most complete:

#. Replace an existing node with a node of your own that has the same inputs and outputs, starting from the
   *Node Template* of its page (for the :ref:`hwprovider_node`, see :ref:`new_hardware_node`).
   Nothing else changes.
#. Add the new information to the output of an existing node, in its ``extra_data`` (see
   :ref:`new_node_extra_data`).
#. Add a new type of node, with its own output (see :ref:`new_node_type`).

.. _new_node_extra_data:

New information in an existing node
-----------------------------------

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
------------------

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
