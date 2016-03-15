# aws-vla-frb wiki
## Searching 200 TB of data for Fast Radio Bursts in AWS


### Plan
- [Move data](move)
  - AWS S3 bucket in place for public data set (`ska-vla-frb-pbs`).
  - All in NRAO archive, but we'd like to reduce the data transfer load there.
  - Some (~60 TB?) at NERSC, all of which should be copied to AWS.
  - It would be nice to publicize the availability of this somehow.
- [Search data](search)
  - `docker-machine` can provision AWS instances.
  - Docker image in place for search pipeline software.
  - Will need to set up persistent storage (AWS EBS) to hold visibility data and candidate files.
  - Could set up search pipeline that auto-detects data and next scan for processing.
  - Need process for saving snapshots, cleaning up old ones (to save $), and keeping track of search products
- [Visualize results](visualize)
  - Jupyter notebook for interactive plot with merged candidate results.

[Comparison of docker containers and virtual machines](http://stackoverflow.com/questions/16047306/how-is-docker-different-from-a-normal-virtual-machine)