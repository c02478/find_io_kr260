# find_io_kr260
First, open schematic pdf file and find the i/o port you want.
Than, use find port name on board in pdf file. etc: D13, D14
Finally, open .xdc file and search known port name, like D13.
You will find out a line down below.
set_property PACKAGE_PIN F8       [get_ports "som240_1_d13"] ;# Bank  66 VCCO - som240_1_d1 - IO_L17P_T2U_N8_AD10P_66

So "F8" is the port name of the FPGA IC. You can choose "F8" in vivado's i/o constraint file.
