### Download The Latest Official RHadoop Releases

* [__ravro-1.0.3__](https://github.com/RevolutionAnalytics/ravro/blob/1.0.4/build/ravro_1.0.4.tar.gz?raw=true)
* [__plyrmr-0.6.0__](https://github.com/RevolutionAnalytics/plyrmr/releases/download/0.6.0/plyrmr_0.6.0.tar.gz)
* [__rmr-3.3.1__](https://github.com/RevolutionAnalytics/rmr2/releases/download/3.3.1/rmr2_3.3.1.tar.gz)
* [__rmr-3.3.1__ for Windows](https://github.com/RevolutionAnalytics/rmr2/releases/download/3.3.1/rmr2_3.3.1.zip)
* [__rhdfs-1.0.8__](https://github.com/RevolutionAnalytics/rhdfs/blob/master/build/rhdfs_1.0.8.tar.gz?raw=true)
* [__rhdfs-1.0.8__ for Windows](https://github.com/RevolutionAnalytics/rhdfs/blob/master/build/rhdfs_1.0.8.zip?raw=true)
* [__rhbase-1.2.1__](https://github.com/RevolutionAnalytics/rhbase/blob/master/build/rhbase_1.2.1.tar.gz?raw=true)

We are limiting the listed downloads to the most recent stable version to simplify things and prevent people from downloading obsolete versions (and we say that from experience). If you have a very strong reason to want to install an old version, though, there is a way.

1. Clone the repo for the package you need
2. `git tag`
3. find the tag corresponding to the version you want
4. `git checkout <that-tag>`
5. `R CMD build <path-to-rmr/pkg>`

From the web interface:

1. Go to repo for the package you need (for rmr < 2.0 go to the now retired RHadoop repo)
2. In the Code tab there is a tag link somewhere in the upper right corner
3. Select release of interest and download
4. Unzip
5. `R CMD build <path-to-rmr/pkg>`

Either way, you can now continue with normal installation instructions

###Prerequisites and Installation

See the package specific pages:

* [ravro](user>ravro>Home)
* [rhdfs](user>rhdfs>Home)
* [rhbase](user>rhbase>Home)
* [rmr](user>rmr>Home)
* [plyrmr](user>plyrmr>Home)
