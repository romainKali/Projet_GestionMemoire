BDIR = bin
IDIR = include
ODIR = obj
SDIR = src

CC = gcc
CFLAGS = -g -Wall -std=gnu99 -I$(IDIR)
LFLAGS = -lm

PROG = $(BDIR)/genlist

_DEPS = job.h list.h outils.h elmlist.h rank.h
DEPS = $(patsubst %,$(IDIR)/%,$(_DEPS))

_OBJS= job.o main.o  list.o outils.o elmlist.o io.o rank.o
OBJS = $(patsubst %,$(ODIR)/%,$(_OBJS))

.PHONY : run all dirs clean delete

run :
	./$(PROG)

all : $(OBJS)
	$(CC) $(OBJS) -o $(PROG)

dirs :
	mkdir  $(ODIR)
	mkdir  $(BDIR)

$(ODIR)/%.o : $(SDIR)/%.c $(DEPS)
	$(CC) $(CFLAGS) -c -o $@ $<

clean :
	rmdir -rf $(ODIR)

delete : clean
	rmdir -rf $(BDIR)