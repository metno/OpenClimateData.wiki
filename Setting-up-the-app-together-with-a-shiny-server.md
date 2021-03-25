The set-up should now be simplified through one script.  

These are the command lines needed to set up the OpenClimateDataPrototype with a shiny-server on Ubuntu: 

```r2
git clone https://github.com/metno/OpenClimateData.git
sudo ./OpenClimateData/set-up.sh
```

In addition, there are further steps needed to set up SSL-certificate, i.e. giving thr IP-address a name within [DNS](https://en.wikipedia.org/wiki/Domain_Name_System) protocol.

More help on setting up shiny servers are provided [here](https://docs.rstudio.com/shiny-server).