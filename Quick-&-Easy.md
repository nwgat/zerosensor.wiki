go home ;)
* `cd /home/pi/`

Install pigpio

* `git clone https://github.com/joan2937/pigpio && cd pigpio`
* `make && make install`
* `sudo pigpiod`

Install dalexgray's htu21 libary and get zerosensor

* `git clone https://github.com/nwgat/zerosensor``
* `git clone https://github.com/dalexgray/RaspberryPI_HTU21DF`
* `cp RaspberryPI_HTU21DF/HTU21DF.py zerosensor/`
* `cd zerosensor && python HTU21DF.py install`

Run zerosensor
* `python2 zerosensor-basic.py &` (basicly logs to data file with format temp,humidity,time
* `python2 zerosensor-db.py &` (logs to mongodb)

Start a web server
* `cd html`
* `python -m SimpleHTTPServer 80`