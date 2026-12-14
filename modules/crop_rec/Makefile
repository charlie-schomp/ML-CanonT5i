# define the module name - make sure name is max 8 characters
MODULE_NAME = crop_rec
MODULE_OBJS = $(BUILD_DIR)/crop_rec.o

# Bilal's crop_rec relies on switch defaults, case fall-through and an
# unusual case layout; this tree's -Werror flags those as errors.
MODULE_CFLAGS += -Wno-switch -Wno-implicit-fallthrough -Wno-misleading-indentation
TOP_DIR = ../..

# include modules environment
include $(TOP_DIR)/modules/Makefile
.DEFAULT_GOAL := $(BUILD_DIR)/module_complete
