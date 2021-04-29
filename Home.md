`# Summary based on Debian with user "esp" and`
`#  https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/linux-setup.html`
`su -`
`usermod -aG sudo esp`
`# and for serial /dev/tty* access:`
`usermod -aG dialout esp`
`exit`
`su`
`apt-get install -y screen git wget flex bison gperf python python-pip python-setuptools cmake ninja-build ccache libffi-dev libssl-dev dfu-util python3 python3-pip python3-setuptools curl libssl-dev libncurses-dev flex bison gperf python-serial python-click python-cryptography python-future python-pyparsing python-pyelftools`
`#  Set python3 as default`
`update-alternatives --install /usr/bin/python python /usr/bin/python3 10`
`# Stop pip from being so vocal:`
`pip install --upgrade pip`
`exit`

`mkdir esp; cd esp`
`git clone --recursive https://github.com/espressif/esp-idf.git`
`#git clone -b v4.2 --recursive https://github.com/espressif/esp-idf.git`

`cd ~/esp/esp-idf`
`./install.sh`

`echo "alias get_idf='. $HOME/esp/esp-idf/export.sh'" >> ~/.bash_aliases`
`# And also for this session:`
`alias get_idf='. $HOME/esp/esp-idf/export.sh'`
`get_idf`

`# ESP-IDF Setup Complete`

`# ESP-IDF arduino-esp32 lib builder install:`
`cd ~/esp`
`git clone https://github.com/espressif/esp32-arduino-lib-builder`
`cd esp32-arduino-lib-builder`

`# Set target config to ESP32 in build.sh:`
`#  TARGETS="esp32c3 esp32s2 esp32" -> TARGETS="esp32"`

`./build.sh`


`#esp32-xbee`
`cd ~/esp`
`git clone --recurse-submodules https://github.com/nebkat/esp32-xbee.git`
`cd esp32-xbee/`
`idf.py build`

`# Flash`
`esptool.py -b 460800 --after hard_reset write_flash --flash_mode dio --flash_freq 40m --flash_size 4MB 0x8000 build/partition_table/partition-table.bin 0x1000 build/bootloader/bootloader.bin 0x10000 build/esp32-xbee.bin 0x210000 build/www.bin`

`# Monitor USB Serial`
`lsusb`
`ls /dev/ttyUSB*`
`screen /dev/ttyUSB0 115200`

