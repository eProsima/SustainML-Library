.. _new_models:

Using other models
==================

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
--------------------------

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
--------------------

The model family, the **Type limiter** of the problem definition, is ``Transformers`` or ``CNNs``.
A new family needs changes in three places, which follow it through the task:

* The Front-End: the list of families (``types_input`` in ``src/qml/screens/SmlProblemDefinitionScreen.qml`` of the
  ``sustainml_framework`` repository) and the hardware offered for each family (``filteredHardwareList()``).
* The :ref:`mlmodelprovider_node`, which receives the family in the ``type`` key of the ``extra_data`` of the
  :ref:`mlmodelmetadata_type`, and chooses or lists the models of the family.
* The :ref:`hwprovider_node`, which receives it in the ``model_family`` key of the ``extra_data`` of the
  :ref:`hardware_constraints_type`, and evaluates the models of the family on the chosen hardware
  (see :ref:`new_hardware_branch`).
