
### WSL2 & Docker:

The general list of steps in case other run into this issue when thinking about WSL 2 and docker:

- [Install WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
- [Update to WSL 2](https://docs.microsoft.com/en-us/windows/wsl/install-win10#update-to-wsl-2)
- [Update WSL 2 linux kernel](https://docs.microsoft.com/en-us/windows/wsl/wsl2-kernel)
- [Install Ubuntu 20.04](https://www.microsoft.com/en-us/p/ubuntu-2004-lts/9n6svws3rx71?rtc=1)
- [Install Docker for Windows](https://docs.docker.com/docker-for-windows/release-notes/) - be sure to enable the WSL2 feature.
- [Install Chef-workstation inside Ubuntu](https://downloads.chef.io/products/workstation)

Open up Ubuntu WSL2 and verify docker connectivity `docker ps --all` connecting to the docker without error.

I was able to successfully use this setup above with chef-workstation (installed in ubuntu - not windows side) to converge kitchen-dokken environment gracefully.  

Big 👍 to this simple setup for DevOps development on Windows.