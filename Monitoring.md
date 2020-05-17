## Monitoring flemzerd daemon

The release package contains a "shinken/" folder. This folder contains configuration files for Shinken/Nagios in the "configuration/" folder, and the monitoring script itself in the "libexec/" folder.

The monitoring script checks if the flemzerd daemon is responsive, eventual configuration errors and notifications. It also collects some metrics, such as:
* Number of tracked, downloaded, currently downloading and removed movies
* Number of tracked removed TV shows
* Number of downloaded and currently downloading episodes
* Daemon response time
* Number of read and unread notifications
* Internal aemon metrics such as the number of goroutines and CPU used by the daemon
