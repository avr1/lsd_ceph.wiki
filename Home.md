
## Install CEPH
### Versions

Official supported CEPH version for Ubuntu 20.04 are Ceph 15 and 16. Ceph 15 software is supported by default Ubuntu archive but Ceph16 needs UCA. See more https://ubuntu.com/ceph/docs/supported-ceph-versions

`git clone -b octopus  https://github.com/ceph/ceph.git`

 `cd ceph`

 `checkout one release into a new branch to avoid detached head state.  : git checkout tags/v15.2.15 -b v15.2.15`

`./install-deps.sh`

`./do_cmake.sh`

`cd build`

for Test cluster only: `make vstart`
Note: make alone will use only one CPU thread, this could take a while. use the -j option to use more threads. Something like make -j$(nproc) would be a good start.
`make vstart -j {# of jobs}`: use  $(nproc) or specify number of jobs explicitly (it's should be <= # of cpu cores). Each job takes roughly 2.5 GB of RAM. Make sure to assign enough memories to VM.`

After build complete,
`../src/vstart.sh -d -n`

`./bin/ceph -s`

## Create block device pool

1. Ensure cluster is in `active + clean` state. Check by `ceph status` look for e.g.`pgs:     192 active+clean`
### CREATE A BLOCK DEVICE POOL

- On the admin node, use the ceph tool to create a pool (we recommend the name ‘rbd’).
`ceph osd pool create {pool-name} {pg-num}`

- Pools need to be associated with an application before use. `ceph osd pool application enable {pool-name} {application-name}` RBD application name is `rbd`. CephFS uses the application name cephfs, RBD uses the application name rbd, and RGW uses the application name rgw.

- On the admin node, use the rbd tool to initialize the pool for use by RBD:

### Or use default pool
ls pool: `ceph osd lspools`
https://computingforgeeks.com/wp-content/uploads/2020/03/ceph-placement-groups.png?ezimgfmt=rs:600x322/rscb23/ng:webp/ngcb23


### Create block device
`rbd create --size {megabytes} {pool-name}/{image-name}` or 
`rbd create --size 1024 foo` If you don’t specify pool when creating an image, it will be stored in the default pool rbd. 

## FIO

set ceph config ENV. otherwise rados_conf_read_file failed. Set using: export CEPH_CONF=~/ceph/build/ceph.conf
Other options to set config.
 * - /etc/ceph/ceph.conf
 * - ~/.ceph/config
 * - ceph.conf (in the current working directory)

