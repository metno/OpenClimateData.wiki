These are the command lines needed to set up the OpenClimateDataPrototype with a shiny-server on Ubuntu (Xenial): 

```r2
## Recipe for setting up a shiny-server and the OpenClimateDataPrototype
#/bin/bash
sudo apt-get update
sudo apt-get -f install
sudo apt-get install r-base-core
sudo apt-get install libnetcdf-dev
sudo apt-get install gdebi-core
sudo apt-get install libjpeg62
sudo apt-get install emacs

## Some dependencies...
sudo apt-get -f install
sudo apt-get -f install libgstreamer-plugins-base1.0-0
sudo apt-get -f install libssl-dev
sudo apt-get -f install libpng-dev
sudo apt-get -f install liblapack-dev

## Install R-studio
wget https://download1.rstudio.org/rstudio-xenial-1.1.456-amd64.deb
sudo dpkg --install rstudio-xenial-1.1.456-amd64.deb

## Install R-packages:
sudo su - -c "R -e \"install.packages('shiny', repos='http://cran.rstudio.com/')\""
sudo su - -c "R -e \"install.packages(c('zoo','ncdf4','leaflet','shinydashboard','plotly'), repos='http://cran.rstudio.com/')\""
sudo su - -c "R -e \"install.packages('git2r', repos='http://cran.rstudio.com/')\""
sudo su - -c "R -e \"install.packages('devtools', repos='http://cran.rstudio.com/')\""
sudo su - -c "R -q -e \"library(devtools); install_github('metno/esd')\""

## Install shiny-server
wget https://download3.rstudio.org/ubuntu-14.04/x86_64/shiny-server-1.5.7.907-amd64.deb
sudo gdebi shiny-server-1.5.7.907-amd64.deb

## Install OpenClimateDataPrototype
git clone https://github.com/metno/OpenClimateData.git

## Set up the server:
sudo emacs /etc/shiny-server/shiny-server.conf
sudo emacs /srv/shiny-server/index.html

## Start the R-shiny-server:
sudo systemctl restart shiny-server

## Check theserver log:
more  /var/log/shiny-server.log
```

In addition, there are further steps needed to set up SSL-certificate, i.e. giving thr IP-address a name within [DNS](https://en.wikipedia.org/wiki/Domain_Name_System) protocol.