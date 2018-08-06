This app can be installed on a local machine (Linux) or a R shiny-server so that it generates a web solution to present climate station data. 

To install: 

```r
git clone https://github.com/metno/OpenClimateData.git
```

You may have to install some libraries before you can set up this app:

```r
sudo apt-get install -f
sudo apt-get install libnetcdf-dev
sudo apt-get install liblapack-dev
```
If everything worked, you should be able to run the app in a test-mode by typing:
```r
./launch.sh
```



Then to set up on the local machine, try:

```r
OpenClimateData/set-up.sh
```




