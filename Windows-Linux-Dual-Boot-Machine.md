# Windows Ubuntu Dual Boot Machine Instructions
[Windows Ubuntu Dual Boot Instructions](https://hackernoon.com/installing-ubuntu-18-04-along-with-windows-10-dual-boot-installation-for-deep-learning-f4cd91b58557)

* It is a good idea to boot up windows, shut down, and boot up Ubuntu again to verify everything is set up right and booting Windows does not corrupt the Ubuntu installation. 
## Linux Setup

(Nvidia drivers are only needed if using CUDA, I usually do this as an early step just in case I run into issues and get the system into an unbootable state (it's happened before)) 
Nvidia Drivers [Here](https://www.mvps.net/docs/install-nvidia-drivers-ubuntu-18-04-lts-bionic-beaver-linux/) and [here](https://www.cyberciti.biz/faq/ubuntu-linux-install-nvidia-driver-latest-proprietary-driver/) or Install [Cuda](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)

Add the following to .bashrc

```
# add nvcc to path
export PATH="/usr/local/cuda-9.0/bin/:$PATH"

# add cuda bin to the path
export PATH="/usr/local/cuda-9.0/lib64/:$PATH"

# add system path to java library path
export LD_LIBRARY_PATH="/usr/local/cuda-9.0/bin/:$LD_LIBRARY_PATH"
export LD_LIBRARY_PATH="/usr/local/cuda-9.0/lib64/:$LD_LIBRARY_PATH"
```

[Google Chrome](https://linuxize.com/post/how-to-install-google-chrome-web-browser-on-ubuntu-18-04/)

[How to create short cuts on desktop](https://linuxconfig.org/how-to-create-desktop-shortcut-launcher-on-ubuntu-18-10-cosmic-cuttlefish-linux) (short cuts can also be copied from /usr/share/applications/)

[Java Open-JDK 8](https://docs.datastax.com/en/archived/cassandra/3.0/cassandra/install/installOpenJdkDeb.html)

* If you end up with multiple java versions on a machine use

`sudo update-alternatives --config java`

[Eclipse Photon](https://www.eclipse.org/photon/)

* Note this is not currently the latest version, but I need it for compatibility with JProfiler
* [Vrapper](http://vrapper.sourceforge.net/home/) for Vim editing
* [JProfiler](https://www.ej-technologies.com/products/jprofiler/overview.html) to track down performance and memory issues (Commercial, 12 day trial license available)

Install gcc and Make

Install Git

Get Curtis Rueden's dotfiles from [here](https://github.com/ctrueden/dotfiles)

Use [myrepos](https://myrepos.branchable.com/) to get code.  (Note I had to call ```mr update``` twice from home directory to get all the code.  The first time I called it, it seemed to retrieve more dotfiles for imagej, imglib and Fiji, then the second time it retrieved the code).  Edit name and email in .gitconfig

Import [ImageJ Preferences](https://github.com/imagej/imagej/tree/master/config) into eclipse following these [instructions](https://help.eclipse.org/kepler/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftimpandexp.htm)


