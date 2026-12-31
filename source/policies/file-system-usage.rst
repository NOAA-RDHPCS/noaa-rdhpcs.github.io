
File System Usage Practices and Policies
========================================

High Performance "Scratch" File System
--------------------------------------

HPFS-scratch file systems are for input and output project
data to run current jobs, NOT long term data storage.
Long term data storage is provided by the NESCC HPSS HSMS
and GFDL PPAN DMF HSMS data archives.
HPFS-scratch file systems are designed for high performance not high
reliability.
**Scratch filesystems are NOT backed up**, therefore there is a small
risk that data could
be lost without any possibility of recovery.
HPFS-scratch on current systems include:
* Ursa/Hera: /scratch(3,4)
* Mercury: /collab2
* PPAN: /xtmp, /vftmp

.. warning::

  Data on HPFS-scratch filesystems is **NOT** backed up.

1. Keep source code and critical configuration files on /home, and
   back up critical data to the NESCC HPSS HSMS and GFDL PPAN DMF
   HSMS data archives.
2. Data idle over 30 days is considered old and should be removed or
   moved to a different storage vehicle.

.. note::

  Use this google doc to assist you with `Ursa/Hera Scratch File
  Management <https://docs.google.com/document/d/1fDssUm61kyACE3l-8A8n6G2gHa_I9kW55DpFO1vpwBk/edit?usp=sharing>`_

3. Tar up old small files (or delete them) to free up space on the
   storage pool and stay under your file count quota.
4. Large files are still optimal for HPC batch job performance.
5. Do not open with O_APPEND unless you really need it.
6. High performance file systems such as Lustre Filesystems are
   designed for high performance and high resiliency. While they are
   good at what they do, they're not very good for very high Meta data
   intensive operations such as du, find, etc. Please avoid running
   such commands to monitor your file space space usage, especially
   from the top of your project level directory.

For more information about projects, see :doc:`Slurm </slurm/index>`

General Parallel File System (GPFS)
-----------------------------------

Gaea GPFS filesystems of ``/gpfs/f[567]`` are the general parallel
file systems which provide project directories for short term project
data. **These filesystems are not backed up**. Users must ensure important
files are
replicated to $HOME or an off-site location.

Data sharing via .../data_untrusted/$USER
-----------------------------------------

For Mercury, Ursa, Hera, there is a "data_untrusted" directory
available in each ``/scratch`` available to share with external
collaborators via the "Untrusted Globus Endpoints".  The PPAN
location is ``/collab1/data_untruster/$USER``

This "data_untrusted/$USER" directory is provided so that you
can transfer data from the system from any external site and is
for transient data only. Data must be removed from this directory as
soon as it's transferred to its final destination.

Your inaction to remove old data from this directory will negatively
impact other users on the system, therefore; failure to comply with
this policy will force us to remove your data without notice. Continued
infractions will result in disabling your access to this directory.

Home File System (HFS)
----------------------

The /home file system (HFS) is for small amounts of critical
labor-intensive data, like source code, that need timely access. The
HFS is backed up nightly and weekly. Nightly backups are kept for a
week, and weekly backups are kept for at least 6 months.

HFS data can be retrieved from our snapshots - please see
:ref:`home_snapshot` for more information.

Each RDHPCS user is given a home directory (/home/First.Last) and a
**50GB** quota on each system (Ursa, Hera, etc.) they have an account
on.

Usage and quota can be checked using the ``sacccount_params``, the
``quota`` commands, or on PPAN, the ``homeuse`` command.
See :doc:`/slurm/index` for details on ``saccount_params``.

If additional storage space is desired, submit a helpdesk ticket to
the appropriate system address with the request and justification.

.. caution::

   Please **DO NOT** run jobs against files in your Home File System
   (HFS). This includes keeping input/output files or executable files
   for a parallel run in your home directory or even using symlinks in
   your home directories that point to your files in your project
   space in the HPFS-scratch filesystem. It puts a tremendous burden on
   the HFS and has an adverse impact on all the users on the system.

Long Term Data Archive Storage
------------------------------
Long term data storage is provided by the `NESCC-HPSS <https://docs.rdhpcs.noaa.gov/data/storage.html#nescc-hpss>`_
and `GFDL-DMF <https://docs.rdhpcs.noaa.gov/data/storage.html#gfdl-archive>`_ data archives.

Data Disposition
----------------

RDHPCS users' data is the responsibility of the user, the PI, and the
Portfolio Manager. The PI or Portfolio Manager, as appropriate, can
initiate a help request to manage data. As a policy matter, RDHPCS
System Management does not initiate the deletion of data belonging to
active users or active projects, except as detailed below.

HPFS (Scratch) Data
###################

Inactive users' and closed projects' data shall be dispositioned by
the PI or Portfolio Manager to maintain efficient usage of RDHPCS
resources. If the PI or Portfolio Manager cannot personally implement
the disposition of the data, the PI or PM can issue a help ticket, and
request that RDHPCS System Management do so.

The RDHPCS program policy is to NOT delete active project HPFS data.
If the PI or Portfolio Manager so directs in a help request, we will
change ownership of active HPFS project data to another project
member.

HFS Data
########

The RDHPCS program policy is to **NOT** delete active users Home File
System (HFS or /home) data, or to change ownership of HFS data. The
Portfolio Manager may issue a help ticket to request special
dispositioning of HFS data.

Deactivated users' HFS data may be removed and saved to the tape
archive system in a retention pool of at least 5 years.

Protecting Restricted Data
##########################

This describes the process to protect the RSTPROD restricted data on Hera.
Hera uses regular Linux group based protection for restricted data.

It is up to the user to make sure that files containing restricted
data are set to have the group as **rstprod** and also to make sure
that permissions for the world are removed.

.. code-block:: shell

  # chgrp -R rstprod $DIR
  # chmod -R rwx-go $DIR

Where $DIR is the directory with the files you want to protect.

When these files are copied to a different location, be sure to
use the **-p** option on the **cp** command, to
preserve the group and the protection for those files:

.. code-block:: shell

  # cp -rp $DIR $TARGET_DIR
