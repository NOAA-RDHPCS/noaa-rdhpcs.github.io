
Filesystem Backup and Recovery
==============================

* ``/home`` and ``/nbhome`` are the only filesystems backed up.

* Use for code and important source files
* **Backed up nightly**.  Use the snapshot directory
    ``/home/$USER/.snapshot`` to see what backups are available

.. _home_snapshot:

Recover Recently Deleted Files from /home or /nbhome
----------------------------------------------------

**Differences between the HPCS**

The home filesystems on the HPCS are backed up regularly with the most
recent week of snapshots available online, allowing users to retrieve
their own files within that time period.  To restore files prior to
that timeframe, submit a helpdesk ticket with complete details.

Use the snapshot directory (``/home/$USER/.snapshot``) to see what backups
are available.   Exact directories will vary by HPCS.

.. code-block:: shell

    $ cd $HOME/.snapshot; ls
    2021-09-09_0015-0600.daily  2021-09-14_0015-0600.daily  2021-09-19_0015-0600.daily
    2021-09-10_0015-0600.daily  2021-09-15_0015-0600.daily  2021-09-20_0015-0600.daily
    2021-09-11_0015-0600.daily  2021-09-16_0015-0600.daily  2021-09-21_0015-0600.daily
    2021-09-12_0015-0600.daily	2021-09-17_0015-0600.daily  2021-09-22_0015-0600.daily
    2021-09-13_0015-0600.daily	2021-09-18_0015-0600.daily  2021-09-23_0015-0600.daily

Use (``cd`` and ``ls``) the relevant snapshot directory to view and
then copy (``cp``) files from that location back into your $HOME
location.
