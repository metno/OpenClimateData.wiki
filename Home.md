# Welcome
Welcome to the OpenClimateDataPrototype wiki! These pages will hopefully explain what the prototype Prototypeapplication is about and help you to install it on your local computer. One example of the app can be found at this [link](http://157.249.178.55:3838/OpenClimateDataPrototype/).

# Principle
This prototype lets you explore climate data from station records. It starts with an overview of the data and lets you then zoom into location of interest and presents you with a time series. It is designed to be flexible so that it can be applied to anywhere  in the world - based on whatever data file is provided. It tries to be smart so that it extracts information required for the operation from the netCDF files. It is designed to be fast by only extracting the data it needs at any time (summary statistics, metadata or a chosen time series) from a local netCDF-file (making use of the direct access functionality). The use of local netCDF files also seperates the app from the database, which may be beneficial security-wise. The prototype can run on a local computer or as a web-based service.

Keywords for this prototype are: user-friendliness, flexibility, smart, fast, and secure. However, I don't know how well it scales if there is a massive user demand (needs to be tested). 

# Description
The prototype is mainly a set of computer code that runs as an R shiny app and extracts information from climate station data stored as netCDF files. The app comes with a set of demonstration data from Met Norway, and is also set up to work with station data from European Climate and assessment Data ([ECA&D](https://www.ecad.eu/dailydata/)) and the Global Historical Climate Network ([GHCN](https://www.ngdc.noaa.gov/docucomp/page?xml=NOAA/NESDIS/NCDC/Geoportal/iso/xml/C00861.xml&view=getDataView&header=none)).

The engine behind the app is the R-package called `esd` which is available from [github.com/metno/esd](https://github.com/metno/esd).

The app is made up of a code part (set-up: global.R; user interface: ui.R; and processing: server.R), a data part, and scripts (*.sh) to update the data and do some house keeping.

Some extra work needs to be done to make this app working with various databases. All that is needed is to read the data from the database into the R environment and use `esd` to save these in the netCDF format (a hybrid CF convention with some extra summary statistics) in the local data folder. This can be set up as a crontab job so that the data is up-to-date on a daily basis. 
