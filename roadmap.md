a list of broad goals (less granular than individual issues)

# dsp restructuring

**motivation** — presently cpu is being utilized inefficiently due to some `supernova` idiosyncrasies. reports of crashes. timesync issue creates awkward wifi workflow.

**proposition**

- standalone audio manager (jack client) with levels and routing
- built in to matron, or separate module IPC with matron
- softcut and fx
- auxiliary interconnection to other applications (ie sc, pd, chuck, etc) and possibly plugin hosting

**short term solutions**

- dual `scsynth` where engine is on one, fx/management on the other
- single `scsynth` with reduced performance


# update process

**motivation** — updates are error prone (disk space shortage, bad update files) and clunky to execute (USB drives). brute-force folder replacement. inefficient cumulative updates (all previous updates always included).

**proposition**

- forthcoming
- perhaps use internet connectivity for automatic update checking/installation

**short term solution**

- improved `update.sh` that performs more error checking, provides feedback


# wifi

**motivation** — wifi subsystem is fragile, many user reports of failure, compatible with narrow range of routers (WPA2 only). known-working internet connectivity could facilitate more graceful update procedure.

**proposition**

- redesign interaction
- use `NetworkManager`


# user project sharing

**motivation** — currently scripts are shared only by contributing to `dust` or by users copy-pasting into `maiden` or transferring files using SFTP.

**proposition**

- SFTP is probably ok
- implement new folder structure plan
- curate a small "community pack" and create actual documentation
- documentation for how to share, how to gather