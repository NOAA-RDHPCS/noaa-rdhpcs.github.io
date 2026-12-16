

Filesystem Backup and Data Retention
====================================

* /home

  * For code and important source files
  * Is backed up nightly.  Look at the snapshot directory
    (/home/.snapshot) to see what options are available

* HPFS-scratch

  * HPFS-scratch file systems are not backed up
  * HPFS-scratch file systems are not purged (except as noted),
    it is up to the individual users to clean up old data.

- Stmp on /scratch3-4 is purged weekly on Monday for data older than 30 days.


.. _home_snapshot:

Recover Recently Deleted Files from /home
-----------------------------------------

**Differences between the HPCS**

The home filesystem is backed up regularly. However, the filesystem
also supports snapshots, which will allow you to retrieve your own
files if they have been deleted over the last few days.

Look at the snapshot directory (/home/$USER/.snapshot) to see what options
are available. Each directory listed there represent a day.

Consider an example:

.. code-block:: shell

    $ ls $HOME/.snapshot
    2021-09-09_0015-0600.daily  2021-09-14_0015-0600.daily  2021-09-19_0015-0600.daily
    2021-09-10_0015-0600.daily  2021-09-15_0015-0600.daily  2021-09-20_0015-0600.daily
    2021-09-11_0015-0600.daily  2021-09-16_0015-0600.daily  2021-09-21_0015-0600.daily
    2021-09-12_0015-0600.daily	2021-09-17_0015-0600.daily  2021-09-22_0015-0600.daily
    2021-09-13_0015-0600.daily	2021-09-18_0015-0600.daily  2021-09-23_0015-0600.daily

You can then access the old files in your copy of your home directory
under the appropriate snapshot.

So, if you want to recover files in your $HOME from January 22nd, 2024:

.. code-block:: shell

    $ cd $HOME/.snapshot/2021-09-22_0015+0000.homeSnap

Copy the files you want from the here, the snapshot,  to anywhere in
your real home.


HPSS (Data Retention)
---------------------

Retention based storage is the HPSS archive policy in Fairmont, to
better manage data growth.

Six retention storage pools (1-5year and Permanent) were created. Each
retention period is set up as a separate file family. This means all
data for a given retention period is stored on the same tapes.

All HPSS projects were then configured to write to one or more of
these pools. Data in these pools expires based upon the retention pool
it was written in and would be deleted upon expiration.

All files in the HPSS archive have been assigned an expiration date
based on the file create time and the retention period it was written
to. Upon expiration files will be deleted from the HPSS archive.

Expired Data Deletion Process
-----------------------------

**User Notification**

Users will be notified of expired data via posted lists and email.
These notifications will take place on or before the first day of the
month following the data's expiration.

For example, data that has an expiration date between October 1 and
October 31 2023 will have its notification posted on or before
November 1, 2023. The expired file list is located on HPSS in
/Expired_Data_Lists/expired.YYYY-MM.txt. All HPSS users have read
access to this file and can retrieve it for review. The file is easily
searchable by HPSS username.

For each file included in the expired list the file owner, file group,
filename/path, and expire date are shown, for example:

``root system /1year/SYSADMIN/nesccmgmt/test_file-1G-11 Jul-6-2023``.

Email notification will also be sent to all users who have data listed
in this file. It is the user's responsibility to regularly check the
posted list for expired files they own. Once deleted these files
cannot be recovered.

**Expired Data - Deletions**

The following table maps out when future deletions will take place.

+------------------+-------------------+-------------+
| Expire Date      | Notification Date | Delete Date |
+==================+===================+=============+
| Dec 1 - Dec 31   | January 1         | February 1  |
+------------------+-------------------+-------------+
| Feb 1 - Feb 28   | March 1           | April 1     |
+------------------+-------------------+-------------+
| Mar 1 - Mar 31   | April 1           | May 1       |
+------------------+-------------------+-------------+
| Apr 1 - Apr 30   | May 1             | June 1      |
+------------------+-------------------+-------------+
| May 1 - May 31   | June 1            | July 1      |
+------------------+-------------------+-------------+
| Jun 1 - June 30  | July 1            | August 1    |
+------------------+-------------------+-------------+
| Jul 1 - Jul 31   | August 1          | September 1 |
+------------------+-------------------+-------------+
| Aug 1 - Aug 30   | September 1       | October 1   |
+------------------+-------------------+-------------+
| Sept 1 - Sept 30 | October 1         | November 1  |
+------------------+-------------------+-------------+
| Oct 1 - Oct 31   | November 1        | December 1  |
+------------------+-------------------+-------------+
| Nov 1 - Nov 30   | December 1        | January 1   |
+------------------+-------------------+-------------+



Data Recovery Policy
--------------------

Occasionally an archive tape is damaged or otherwise becomes partially
unreadable. When that happens, the local RDHPCS staff works with the
manufacturer to troubleshoot the problem and take additional steps to
attempt to recover the missing data.

Very rarely, even with these additional efforts, we are unable to
recover missing files. The user will be told which files
we cannot recover.

In that case, the user has one further option. There are a number of
outside recovery services which will make further attempts at recovery
for a fee. Some charge a flat fee, some charge more if they are able
to recover than if they are unable to recover.

If the user wishes to sign up for such a service and pay the fee,
RDHPCS will handle the logistics of shipping and other coordination
with the recovery service.

