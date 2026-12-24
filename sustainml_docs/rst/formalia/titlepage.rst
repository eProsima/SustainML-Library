.. image:: /rst/figures/sustainml-title-green.png
  :class: only-light sustainml-title-logo
  :align: center
  :alt: SustainML
  :target: http://www.sustainml.eu/

.. image:: /rst/figures/sustainml-title-white.png
  :class: only-dark sustainml-title-logo
  :align: center
  :alt: SustainML
  :target: http://www.sustainml.eu/

.. rst-class:: sustainml-title-page

SustainML
*********

Application Aware, Life-Cycle Oriented Model-Hardware Co-Design Framework for Sustainable, Energy Efficient ML
Systems project.

*SustainML* is a framework and an associated toolkit that helps AI developers take energy efficiency and carbon
footprint into account when they design a machine learning (ML) solution.
Starting from the description of the problem given by the user, the *SustainML Framework*:

* Works out the ML goal of the problem (for instance, image classification or text generation), or takes the one the
  user chooses.
* Proposes an ML model for that goal, taken from its knowledge graph of models, or evaluates the model the user
  chooses (for instance, one found in a Hugging Face search).
* Estimates the latency, power consumption and memory footprint of that model on the hardware selected by the user:
  the architectures of a GPU and processing-in-memory simulator, an Axelera AI board (running YOLO models) or an FPGA
  (running U-Net models).
* Estimates the energy consumption and the carbon footprint of the model with the carbon intensity of the electricity
  grid of the country where it is going to run.

The user can ask for several models at once, compare them, and reiterate a problem so that the framework proposes
other models, either manually or automatically until a desired carbon footprint and memory footprint are met.
The framework can also search Hugging Face models, compare them, and describe a dataset given by the user.

The framework follows a human-centric, interactive and transparent design: it shows every intermediate result (ML goal,
model, hardware figures and carbon footprint) to the user, who makes the decisions.
The common optimization approaches of AutoML, by contrast, are black-box and fully automated.

.. grid:: 1 1 2 2
   :gutter: 3
   :class-container: sustainml-cards

   .. grid-item-card:: :octicon:`download;1.2em` Install it
      :link: installation_installers
      :link-type: ref

      Install the whole framework on Ubuntu 24.04 or Windows with its installer, without building anything.

   .. grid-item-card:: :octicon:`container;1.2em` Run it with Docker
      :link: installation_docker
      :link-type: ref

      Deploy the whole framework, desktop application included, with Docker Compose.

   .. grid-item-card:: :octicon:`tools;1.2em` Install from sources
      :link: installation_framework
      :link-type: ref

      Build the library, the module nodes and the desktop application with colcon.

   .. grid-item-card:: :octicon:`book;1.2em` User manual
      :link: user_manual_overview
      :link-type: ref

      Define a problem, read and compare the results, and save your work, screen by screen.

   .. grid-item-card:: :octicon:`stack;1.2em` Architecture
      :link: architecture
      :link-type: ref

      The Front-End, the Back-End and the six module nodes, and the data they exchange.

   .. grid-item-card:: :octicon:`plug;1.2em` Maintaining and extending
      :link: extending_framework
      :link-type: ref

      Adapt the framework to other hardware, other models or new tasks.

   .. grid-item-card:: :octicon:`tag;1.2em` Release notes
      :link: release_notes
      :link-type: ref

      What each version of the framework brings.

.. raw:: html

   <hr>

.. image:: /rst/figures/eu_flag.png
  :height: 45px
  :align: left

This project has received funding from the European Union's Horizon Europe research and innovation programme
(HORIZON-CL4-2021-HUMAN-01) under grant agreement No 101070408.
