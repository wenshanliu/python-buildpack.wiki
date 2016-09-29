This is a custom buildpack for Cloud Foundry forking from https://github.com/cloudfoundry/python-buildpack. It adds installation of pdf2htmlEx and ghostscript. 
For pdf2htmlEx, refer tohttps://github.com/LeoKotschenreuther/python-pdf2htmlEX-buildpack/wiki.
For ghostscript, following these steps:
- Use Docker to make a container with Ubuntu 14.04 system which is the same as Cloud Foundry.
- Install ghostscript in the Ubuntu docker container. 
  Don't run 'sudo apt-get install ghostscript', you'll only get older version, which is 9.10 as of now. Download the newer version of ghostscript source from http://www.ghostscript.com/download/gsdnld.html. In current example, we use 9.19 version ghostscript-9.20.tar.gz. 