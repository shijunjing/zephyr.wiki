## [https://docs.zephyrproject.org/latest/getting_started/index.html](https://docs.zephyrproject.org/latest/getting_started/index.html)
### Install higher version cmake firstly:
```
jshi19@ub2-uefi-b01:~$ git clone https://github.com/Kitware/CMake.git
jshi19@ub2-uefi-b01:~/CMake$ git checkout v3.17.2
jshi19@ub2-uefi-b01:~/CMake$ ./bootstrap --parallel=5
jshi19@ub2-uefi-b01:~/CMake$ make -j 5
jshi19@ub2-uefi-b01:~/CMake$ sudo make install
```