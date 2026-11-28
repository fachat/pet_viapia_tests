
ROMS=tb_08_grp1.rom tb_08_grp6a.rom tb_08_grp11a.rom \
	tb_08_grp7.rom tb_08_grp12.rom tb_08_grp14.rom

all: $(ROMS)

XAOPTS=-XMASM -XC

%.rom: %.a65
	xa $(XAOPTS) -P $(basename $@).lst -o $@ $<

clean:
	rm -f *.rom
