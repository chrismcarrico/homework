# Build the SPCE 5005 final project PDF inside the texbuilder container
# (image source: ~/Source/texbuilder).

NAME               := carrico_spce5005_final
TEXBUILDER_VERSION := 0.1.0
IMAGE              := texbuilder:$(TEXBUILDER_VERSION)
BUILD_DIR          := build

DOCKER_RUN := docker run --rm -u $(shell id -u):$(shell id -g) -e HOME=/tmp \
	-v "$(CURDIR)":/project -w /project $(IMAGE)

.PHONY: all build clean help

all: build

# Aux files go in $(BUILD_DIR)/; the finished PDF is copied next to the .tex
build:
	@echo "Building $(NAME).pdf with $(IMAGE)..."
	@$(DOCKER_RUN) latexmk -pdf -bibtex -outdir=$(BUILD_DIR) \
		-interaction=nonstopmode -halt-on-error $(NAME).tex > /dev/null 2>&1 || \
		(echo "ERROR: LaTeX compilation failed. Check $(BUILD_DIR)/$(NAME).log"; exit 1)
	@cp $(BUILD_DIR)/$(NAME).pdf .
	@echo "✓ Built $(NAME).pdf"

clean:
	@echo "Cleaning build artifacts..."
	@rm -rf $(BUILD_DIR) $(NAME).pdf
	@echo "✓ Cleaned"

help:
	@echo "SPCE 5005 Final Project"
	@echo ""
	@echo "Usage:"
	@echo "  make build   - Build $(NAME).pdf in the $(IMAGE) container"
	@echo "  make clean   - Remove $(BUILD_DIR)/ and the PDF"
	@echo "  make help    - Show this message"
