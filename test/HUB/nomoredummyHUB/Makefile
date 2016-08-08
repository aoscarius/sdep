##
# University of Naples Federico II
# Master of Embedded System
#
# Academic Year: 2015-2016
#
# Group Number: 2
# Engineers: Castello Oscar
#            Iorio Raffaele
#
# Project: sdepProtocol Master
##

# Internal define
CC = gcc
SRC = $(wildcard *.c)
OBJ = $(SRC:.c=.o)

LIBSRC = $(wildcard ./sdepLibrary/*.c)
LIBHDR = $(wildcard ./sdepLibrary/include/*.h)
LIBNAME = libsdep

PLIBSRC = $(wildcard ./sdepPHYLibrary/*.c)
PLIBHDR = $(wildcard ./sdepPHYLibrary/*.h)
PLIBNAME = libsdepphy

MTARGET = all

# Setting flags
CFLAGS := -O2 -std=c99 -Wall -I./sdepLibrary/include -I./sdepPHYLibrary -L.
LIBS := -lsdep -lsdepphy

all: libsdep.a libsdepphy.a nomoredummyHUB

debug: CFLAGS += -ggdb
debug: MTARGET = debug
debug: all

nomoredummyHUB: $(OBJ)
	@echo " [CC] Building "$@" from:" $?
	@$(CC) $(CFLAGS) -o $@ $? $(LIBS)
	
libsdep.a: $(LIBSRC) $(LIBHDR)
	@$(MAKE) -C ./sdepLibrary $(MTARGET)

libsdepphy.a: $(PLIBSRC) $(PLIBHDR)
	@$(MAKE) -C ./sdepPHYLibrary $(MTARGET)

clean:
	@$(MAKE) -C ./sdepLibrary clean
	@$(MAKE) -C ./sdepPHYLibrary clean
	@echo " [CLEAN] Delete all object files "
	-@rm -rf *.o nomoredummyHUB
