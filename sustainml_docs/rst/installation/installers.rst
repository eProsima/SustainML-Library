.. _installation_installers:

SustainML Framework installers
==============================

This page explains how to install the :ref:`SustainML Framework <index_introduction>` with its installers, the
quickest way to use it: nothing has to be built.
It has the following sections:

* :ref:`installation_installers_ubuntu`
* :ref:`installation_installers_windows`
* :ref:`installation_installers_first_start`
* :ref:`installation_installers_settings`

The installers are attached to the `releases of the SustainML Framework repository
<https://github.com/eProsima/SustainML-Framework/releases>`_:

* ``sustainml_<version>_ubuntu24.04_amd64.deb``: package for Ubuntu 24.04 (64-bit, amd64).
* ``SustainML-<version>-Windows-x64-Setup.exe``: installer for 64-bit Windows 11, or Windows 10 version 21H2 (build
  19044) or later.

Both install the whole framework, already compiled: the module nodes, the back end, the Neo4j database of the ML Model
Provider and the desktop application.
They start everything with a single ``sustainml`` command or shortcut.

The ``llama3`` language model runs on the same computer, and the steps that use it (defining a problem, the Hugging Face
search and the comparison of models) need about 8 GB of memory.
SustainML shows a warning when it starts with less memory.

.. _installation_installers_ubuntu:

Ubuntu 24.04
------------

Install the package with apt, which also installs the system libraries it needs (Qt 5, Java 21 and Python 3.12):

.. code-block:: bash

    sudo apt install ./sustainml_<version>_ubuntu24.04_amd64.deb

Everything is installed in ``/opt/sustainml``.
Start SustainML from the applications menu, or from a terminal:

.. code-block:: bash

    sustainml

To uninstall it, remove the package and, optionally, the user data:

.. code-block:: bash

    sudo apt remove sustainml && \
    rm -rf ~/.local/share/sustainml ~/.config/sustainml

The downloaded models are kept in the usual shared folders, ``~/.ollama/models`` and ``~/.cache/huggingface``.

.. _installation_installers_windows:

Windows
-------

On Windows, SustainML runs in its own Linux system, the ``SustainML-WSL`` distribution of the Windows Subsystem for
Linux (WSL 2): Ubuntu 24.04 with the SustainML package installed.
Its desktop application opens as a normal Windows window.

#.  Run ``SustainML-<version>-Windows-x64-Setup.exe``.
    If WSL is missing or too old, setup installs it (Windows asks for administrator permission), then asks to restart
    Windows and to run setup again.
#.  Choose the installation folder, by default ``%LOCALAPPDATA%\SustainML``.
    No administrator rights are needed for this step.
    The Linux system takes about 14 GB after the first start.
#.  Start SustainML from the desktop or from the Start menu.

The Start menu folder *SustainML* also holds *SustainML terminal*, a terminal in the Linux system, and *Uninstall
SustainML*.
If SustainML is already installed, setup asks before replacing it; everything kept inside the Linux system (downloads,
saved results and settings) is then deleted.

In the file dialogs of the application, the ``Windows`` folder leads to the Windows user folder, for example to choose
a dataset.
The saved results are in ``\\wsl$\SustainML-WSL\home\sustainml\.local\share\sustainml``, which can be opened from the
Windows Explorer.

WSL can use half of the memory of the computer by default, so the 8 GB that ``llama3`` needs mean a computer with
16 GB.
The memory of WSL is set in the file ``.wslconfig`` of the Windows user folder (``%UserProfile%\.wslconfig``), for
example:

.. code-block:: ini

    [wsl2]
    memory=8GB

When that memory is full, WSL swaps to a file on drive ``C:``, even if SustainML is installed on another drive, so keep
a few GB free on ``C:``.

To uninstall SustainML, use *Uninstall SustainML* in the Start menu, or Windows' installed apps.
This removes the ``SustainML-WSL`` distribution with everything in it, the shortcuts and the installation folder; WSL
itself stays installed.

.. _installation_installers_first_start:

First start
-----------

The first start downloads, without any manual step, the parts that are too heavy for the installers, and shows its
progress in a window:

* The Python packages of the nodes, with NVIDIA GPU support when ``nvidia-smi`` finds a GPU.
* The Ollama runtime (unless Ollama is already installed or running) and the ``llama3`` model.
* The ``BAAI/bge-large-en`` embedding model of the ML Model Provider.

It takes a while: up to about half an hour, depending on the connection and the computer.
The Hugging Face models selected in the application are downloaded when they are needed.
If the first start is interrupted, ``sustainml --setup`` prepares the environment again (on Windows, from *SustainML
terminal*).

Without an NVIDIA GPU, ``llama3`` runs on the processor: defining a problem takes a few minutes, and a Hugging Face
search or a comparison of models can take more than ten.

To estimate the hardware figures of a Hugging Face model, SustainML downloads the model and loads it whole in 16-bit
precision, which needs about 2 GB of memory per billion parameters.

.. _installation_installers_settings:

Settings and user data
----------------------

Optional settings go in the file ``~/.config/sustainml/sustainml.env``, which is read each time SustainML starts.
For example, gated Hugging Face models need a personal `Hugging Face access token
<https://huggingface.co/settings/tokens>`_:

.. code-block:: bash

    mkdir -p ~/.config/sustainml && \
    echo 'HF_TOKEN=<your_huggingface_token>' >> ~/.config/sustainml/sustainml.env

On Windows, run these commands in *SustainML terminal*.
Restart SustainML afterwards.

The user data is kept in ``~/.local/share/sustainml``: the Python environment, the Neo4j data, the saved results and the
logs.

.. note::

    The installers are built from the ``installer/deb`` and ``installer/windows`` folders of the `SustainML Framework
    repository <https://github.com/eProsima/SustainML-Framework>`_, which explain how to build them.
