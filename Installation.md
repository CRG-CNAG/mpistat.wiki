* Set up the clickhouse server
* Get the dependencies set up
  * MPI
  * Boost C++ Library
  * Google Protocol Buffers Library
  * libcircle
* Clone the mpistat repo and set the MPISTAT_HOME environment variable to this location
* Make a local copy of bin/activate.sh.example called bin/activate.sh and edit appropriately
* Build the mpistat binary by running make in the src folder
* Edit the qos / queue in the slurm / UGE templates (we will shortly make this a config option and templatised in the jinja templates so this step will not be needed in future)
* Give it a try as a non-root user to a folder that the test user has permissions to traverse
* Once you are happy that things are working correctly you can let it loose on a full filesystem as root.

(Obviously running anything as root is done at your own risk. Take note of items 15 and 16 in the License associated with this work.)