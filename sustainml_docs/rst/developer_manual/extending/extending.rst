.. _extending_framework:

Maintaining and Extending the Framework
=======================================

The *SustainML Framework* was designed to outlive the project that created it.
It is built from independent modules with defined interfaces, so each part can be maintained, replaced or extended
on its own: to evaluate models on other hardware, to propose other models, or to add new steps to the analysis of a
machine learning problem.

The following pages explain how to extend each part:

* :ref:`new_hardware`: how to evaluate models on other hardware.
* :ref:`new_models`: how to propose and evaluate other models.
* :ref:`new_node`: how to add new information or new nodes, and how to build and run any of these changes.

.. _extending_modularity:

.. rubric:: A modular framework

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

.. rubric:: Where to start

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

.. toctree::
   :maxdepth: 1
   :hidden:

   hardware
   models
   nodes
