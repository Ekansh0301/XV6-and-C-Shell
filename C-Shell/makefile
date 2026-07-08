SOURCES = \
	src/main.c \
	src/core/color.c \
	src/core/display.c \
	src/parser/command.c \
	src/parser/custom.c \
	src/builtins/hop.c \
	src/builtins/reveal.c \
	src/builtins/seek.c \
	src/builtins/neonate.c \
	src/builtins/proclore.c \
	src/builtins/signal.c \
	src/runtime/log.c \
	src/runtime/linkedlist.c \
	src/runtime/iman.c

CFLAGS = -Wall -Wextra -Werror -O2
CFLAGS += -Isrc

a.out: $(SOURCES)
	gcc $(CFLAGS) $(SOURCES) -o a.out