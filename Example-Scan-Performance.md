Isilon system at CRG
====================
This is the typical performance of a scan of the isilon system at CRG. We use 128 mpi workers. The slope is initially steep since some of the nodes in our isilon cluster are equipped with SSDs to improve metadata performance. The scan quickly scans through the metadata data held on these nodes but then slows down as it reaches the metadata that is not on SSD. If we had SSD metadata in all the nodes of the cluster the full scan would likely only take around 4 hours.

![Example of mpistat scan progress on CRG Isilon system.](mpistat_progress_crg.png)