
RDHPCS Super Intelligent (SI) Operations
========================================

As `Agentic AI <https://www.nvidia.com/en-us/glossary/ai-agents>`_
finds valid use cases within NOAA, RDHPCS attempts to bound
the risk associated with its use. To that end, the RDHPCS program has
developed an `interim policy <https://docs.google.com/document/d/1PALJXUNQYjhG7xq-fVkn5xIFbixx--Kd0whLBbzcppk/edit?tab=t.0>`_
to address the security concerns associated with SI. Until we develop
appropriate technical measures, all agentic SI processes will be terminated
on ALL RDHPCS resources (Hera, Ursa, Mercury, Gaea & Cloud).

A succinct version of the policy is stated below.

.. attention::

  Any of these statements may be overridden by current or future Commerce/NOAA policy.

* Use only approved and NOAA-supplied SI (AI) products/keys. This explicitly
  excludes personally, employer or collaborator supplied tools. All agentic
  SI (AI) harnesses are specifically prohibited unless exceptions are
  explicitly made via the program, through the help desk.
* **Compute Nodes: Use of compute nodes for AI training and local inference is
  allowed using locally supplied data.**
* The RDHPCS team is working on a sandbox (or similar) solution to provide
  users with a more permissive and safe environment. This solution will
  provide:

  * Limited access to our local /home and /scratch file systems. It will
    allow access only to specifically permitted directories (those owned
    by the group the user belongs to)

    * No access to Restricted Data (rstprod) on the /scratch file systems

  * Limited access to internet resources via a whitelist

    * No access to the HPSS Tape Archive (hsi/htar)
    * No ability to SSH outside of the sandbox environment

  * No ability to submit Batch jobs or run SLURM commands from within
    the sandbox
  * No access to account information (passwd, shadow, and group)
    beyond the designated user and project
  * An ability to monitor which user is running an SI model.
    (All models not run in a restrictive environment will be terminated.)


