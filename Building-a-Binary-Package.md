Joy includes a script named [build_pkg](https://github.com/cisco/joy/blob/master/build_pkg) that uses [fpm](https://github.com/jordansissel/fpm) to build a Joy RPM, deb or MacOS X pkg.  Only CentOS 7, Debian Stretch (9.1), Ubuntu 16.04 LTS and MacOS X Sierra (10.12) have been tested.
Follow the [FPM installation instructions](http://fpm.readthedocs.io/en/latest/installing.html) to install fpm on your build host.

## RPM
On CentOS or RHEL 7, run the following command to ensure all your build dependencies are installed:
```
yum -y install gcc git libcurl libcurl-devel libpcap libpcap-devel make openssl openssl-devel python python2-pip rpm-build ruby rubygems
```
If you plan to use the default Gzip compression for the JSON output files, run the following as well:
```
yum -y install zlib zlib-devel
```
NOTE: bzip2 compression is not yet supported and development is in progress.
Use git to checkout the latest Joy code:
```
git clone https://github.com/cisco/joy.git
```
Change to the joy subdirectory.
```
cd joy
```
Build the RPM using the master branch:
```
./build_pkg -t rpm
```
If you want to build Joy from a different branch, checkout that branch and run build_pkg specifying the branch:
```
git checkout your-branch-name; ./build_pkg -t rpm -r your-branch-name
```

## Deb

## MacOS X Pkg