
# Basic Makefile for a simple C program
# File must be named "Makefile" or "makefile"

# Variables
CC = gcc
CFLAGS = -Wall -Wextra -std=c99
TARGET = main00
SOURCE = main.c

# Default target (first target in file)
$(TARGET): $(SOURCE)
	$(CC) $(CFLAGS) $(SOURCE) -o $(TARGET)

# Clean up compiled files
clean:
	rm -f $(TARGET)

# Phony targets (not actual files)
.PHONY: clean