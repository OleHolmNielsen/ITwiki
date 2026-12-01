========================
AMD ROCm
========================

Click on a heading to expand or collapse it, or use the menu bar on the left.

This page documents how to deploy an EL Linux server with AMD_ Instinct_ GPUs
using the ROCm_ HPC and AI software stack.
See also this `Wikipedia article <https://en.wikipedia.org/wiki/ROCm>`_.

.. _AMD: https://www.amd.com
.. _Instinct: https://www.amd.com/en/graphics/instinct-server-accelerators
.. _ROCm: https://www.amd.com/en/graphics/servers-solutions-rocm
.. _ROCm for HPC: https://www.amd.com/en/graphics/servers-solutions-rocm-hpc

ROCm documentation
======================

* AMD_ `ROCm Documentation <ROCm_Documentation_>`__.

* `HowTo Material <https://rocmdocs.amd.com/en/latest/how_to/all.html>`_.
* `GPU-Enabled MPI`_.

.. _ROCm_Documentation: https://rocmdocs.amd.com/en/latest/
.. _GPU-Enabled MPI: https://rocmdocs.amd.com/en/latest/how_to/gpu_aware_mpi.html

Compilers and libraries
========================

* HIP_ is a C++ Runtime API and Kernel Language that allows developers to create portable applications for AMD and NVIDIA GPUs from single source code.

* Numba_ is a just-in-time compiler for Python that works best on code that uses NumPy arrays and functions, and loops.

* clMathLibraries_
* clBLAS_ software library containing BLAS functions written in OpenCL.

.. _HIP: https://github.com/ROCm-Developer-Tools/HIP
.. _Numba: https://numba.readthedocs.io/en/stable/user/5minguide.html
.. _clMathLibraries: https://github.com/clMathLibraries/
.. _clBLAS: https://github.com/clMathLibraries/clBLAS

Software installation
=========================

The `ROCm installation for Linux`_ guide documents installation on RHEL.
See also the `Quick Start`_ guide.

Note: Use this matrix to view the ROCm compatibility across successive major and minor releases:
https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html
which contains a number of version requirements for software packages.
For example, OpenMPI requires these communication framework versions to work with ROCm_ 6.2:

* UCC_ >=1.3.0
* UCX_ >=1.15.0

.. _UCC: https://github.com/ROCm/ucc
.. _UCX: https://github.com/ROCm/ucx

Install packages
-----------------

You must first enable the EPEL_ repository.
Install kernel packages::

  dnf install kernel-headers kernel-devel

Install ROCm_ RPMs as documented in
`Installation via native package manager <https://rocm.docs.amd.com/projects/install-on-linux/en/latest/install/native-install/index.html>`_.
The Yum repositories ``amdgpu.repo, rocm.repo`` will be enabled for installation.

Now install::

  dnf install amdgpu-dkms

and **reboot the server**.

Then install ROCm_::

  dnf install rocm

Finally follow the `Post-installation instructions <https://rocm.docs.amd.com/projects/install-on-linux/en/latest/install/post-install.html>`_::

  tee --append /etc/ld.so.conf.d/rocm.conf <<EOF
  /opt/rocm/lib
  /opt/rocm/lib64
  EOF
  ldconfig
  export PATH=$PATH:/opt/rocm-6.2.2/bin
  dkms status

Verify the ROCm_ installation::

  /opt/rocm-6.2.2/bin/rocminfo
  /opt/rocm-6.2.2/bin/clinfo

The software is installed under the ``/opt`` directory.
Some useful commands are:

* AMD ROCm_ System Management Interface (SMI) command::

    /opt/rocm-X.X.X/bin/rocm-smi 

The directory name depends on the installed versions of ROCm_.

.. _ROCm installation for Linux: https://rocm.docs.amd.com/projects/install-on-linux/en/latest/
.. _Linux installation: https://rocm.docs.amd.com/en/latest/deploy/linux/os-native/install.html
.. _Quick Start: https://rocm.docs.amd.com/en/latest/deploy/linux/quick_start.html
.. _EPEL: https://docs.fedoraproject.org/en-US/epel/

Add UNIX groups render and video
---------------------------------

Two new UNIX groups ``video,render`` should be created::

  sudo usermod -a -G render,video $LOGNAME

and all ROCm_ users must be added to those groups.

.. note::

   If a ``modules`` user is used for building modules, this user must also be added to those groups.

On some Linuxes (unfortunately not EL8 Linux) you can configure all new users to have these groups by appending to the file ``/etc/default/useradd``::

  ADD_EXTRA_GROUPS=1
  EXTRA_GROUPS=video
  EXTRA_GROUPS=render

The section `Setting Permissions for Groups <https://rocm.docs.amd.com/en/latest/deploy/linux/prerequisites.html#setting-permissions-for-groups>`_
states that a file ``/etc/adduser.conf`` should be created.
However, such a file is **not** used by EL Linux installations.

Install ROCm runtimes
---------------------------

The `Quick Start`_ guide shows how to install the ``rocm-hip-libraries`` meta-package on EL8::

  dnf install rocm-hip-libraries 

Install the `ROC tracer`_ library::

  dnf install roctracer roctracer-devel

.. _ROC tracer: https://rocm.docs.amd.com/projects/roctracer/en/latest/
