# Linux/macOS: requer g++, ncurses e sqlite3
# Debian/Ubuntu: sudo apt install g++ make libncurses-dev libsqlite3-dev
CXXFLAGS ?= -O2 -Wall
SRC = main.cpp controladorasapresentacao.cpp controladorasservico.cpp dominios.cpp

imoveis: $(SRC) $(wildcard *.h)
	$(CXX) $(CXXFLAGS) -o $@ $(SRC) -lncurses -lsqlite3

run: imoveis
	./imoveis

clean:
	rm -f imoveis

.PHONY: run clean
