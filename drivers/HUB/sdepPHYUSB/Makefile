##
## @project: SDEP Simple Data Exchange Protocol v0.9.0-rc
##
## @sybproject: SDEP USB Physical Driver v0.9.0-rc
##
## @author:  Castello Oscar
##           Iorio Raffaele
##
## @file:    Makefile
##
## @date:    18 July 2016
##
## @license: This work is licensed under the Creative Commons
##           Attribution-NonCommercial-ShareAlike 4.0 International License.
##           To view a copy of this license, visit http://creativecommons.org/licenses/by-nc-sa/4.0/.
##

obj-m := sdepPHYUSB.o
sdepPHYUSB-objs := sdepPHYUSB_lib.o sdepPHYUSB_main.o

KERNEL_SOURCE := /lib/modules/$(shell uname -r)/build
PWD := $(shell pwd)

default:
	${MAKE} -C ${KERNEL_SOURCE} SUBDIRS=${PWD} modules
		
debug:
	${MAKE} -C ${KERNEL_SOURCE} SUBDIRS=${PWD} modules EXTRA_CFLAGS+=-DDEBUG 
	
clean:
	${MAKE} -C ${KERNEL_SOURCE} SUBDIRS=${PWD} clean
