
System Usage
============

.. _login_node_usage:

Login Node Usage
----------------

The login (front end) nodes are a part of the service nodes-providing
access to the rest of the cluster. Login nodes are not intended for
computation. Instead, they should be used for code and batch job
management tasks. Running heavy processes directly on the login nodes
may negatively impact other users who interact with the cluster.

Login nodes should be used for tasks similar to the following:

- Edit and compile code
- Organize data on project and home directories
- Submit jobs (batch, dtn, etc, ...)
- Monitor jobs.

Use compute nodes for other processes that require more cores, longer
run times, or more memory.

Run tools such as Matlab, IDL, etc., on a compute note. Follow these
:ref:`instructions <interactive-jobs>` to get interactive access to
a compute node.

Run VS Code and similar tools on a compute node, through the Parallel
Works ACTIVATE platform. See the :ref:`run_vscode` section for
information and instructions.


.. _cron_usage_policy:

Cron and scrontab usage
=======================

To schedule recurring jobs, :ref:`cron <cron_scron>` is provided for users. On
most systems, cron jobs will be started on service or login nodes; therefore
the login node usage policy applies to cron jobs.

However, on systems such as Gaea and PPAN, cron is no longer permitted.
Instead, you must use :ref:`scrontab <rdhpcs_scrontab>`.

Any process launched from cron or scrontab must be one of the following:

- A call to a workflow manager for controlling recurring tasks
- other scripts that submits or manages jobs in the batch system
- short running (less than 2 minute) data manipulation task

To ensure cron and scrontab jobs do not overload the service or login nodes,
please consider the following:

Cron/Scrontab Dos
-----------------

- Review your crontab/scrontab entries once a month and
  remove unneeded entries to assure efficient RDHPCS resource
  utilization! It is easy to forget to remove your crontab entries at
  the conclusion of your experiment.
- Remove all "busy waits" (tight loops without sleeps) from
  workflow management scripts.
- Add a line ``MAILTO=First.Last@noaa.gov`` to the top of your crontab or add
  scrontab directive ``--mail-user=<email>`` to your scrontab, so you get
  emails for cron job output (errors).
- Launch additional Slurm jobs using :command:`sbatch` to the appropriate
  cluster/partition for compute or long-running data manipulation tasks.

Cron/Scrontab Don'ts
--------------------

- Do not redirect the output of your cron jobs to /dev/null. This
  will make it impossible for you to be notified of problems with your
  cron job.
- Do not rely on cron jobs running on specific hosts. Your crontab
  will be visible from all front ends, and jobs may be launched from
  any available frontend. (See Chron for more details).
- Do not run :command:`scp`, :command:`rsync`, and :command:`tar` processes
  which last more than 2 minutes directly on the cron servers. They are most
  likely suited for the *service* or one of the serial parallel environments:
- Do not have a run frequency shorter than every 10 minutes outside an approved
  real-time reservation, or nor shorter than three (3) minutes when in an
  approved real-time reservation.
- Do not run compute tasks or large data management tasks from cron, as they
  will have a negative impact on all users and may cause system instability
  problems. Such processes may be killed without warning.

