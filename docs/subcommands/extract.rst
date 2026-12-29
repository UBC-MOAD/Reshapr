.. Copyright 2022 – present, UBC EOAS MOAD Group and The University of British Columbia
..
.. Licensed under the Apache License, Version 2.0 (the "License");
.. you may not use this file except in compliance with the License.
.. You may obtain a copy of the License at
..
..    https://www.apache.org/licenses/LICENSE-2.0
..
.. Unless required by applicable law or agreed to in writing, software
.. distributed under the License is distributed on an "AS IS" BASIS,
.. WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
.. See the License for the specific language governing permissions and
.. limitations under the License.

.. SPDX-License-Identifier: Apache-2.0


******************************
:command:`extract` Sub-command
******************************


Contents
========

* :ref:`ReshaprExtractYAMLFile`
* :ref:`ReshaprExtractResampleYAMLFile`
* :ref:`ReshaprDaskClusterYAMLFile`
* :ref:`ReshaprModelProfileYAMLFiles`


.. _ReshaprExtractYAMLFile:

:command:`extract` Process Configuration File
=============================================

Example:

.. literalinclude:: extract_example.yaml
   :language: yaml

The ``dest dir`` value in the ``extracted dataset`` section must point to an
existing directory.
The extraction stops before opening the source data if this path is missing or
is not a directory.
Reshapr does not create the destination directory automatically.

Details: Coming soon...


.. _ReshaprExtractResampleYAMLFile:

:command:`extract` Process Configuration File for Resampling
============================================================

Example:

.. literalinclude:: extract_resample.yaml
   :language: yaml

Details: Coming soon...


.. _ReshaprDaskClusterYAMLFile:

Dask Cluster Configuration File
===============================

Example:

.. literalinclude:: ../../cluster_configs/salish_cluster.yaml
   :language: yaml

Details: Coming soon...
