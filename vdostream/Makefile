ARCH        ?= aarch64
VERSION     ?= 12.11.0
VDO_FORMAT  ?= h264
UBUNTU_VERSION ?= 24.04
OUTPUT_DIR  := build

.PHONY: build clean

build:
	DOCKER_BUILDKIT=1 docker build \
	  --platform=linux/amd64 \
	  --build-arg ARCH=$(ARCH) \
	  --build-arg VERSION=$(VERSION) \
	  --build-arg UBUNTU_VERSION=$(UBUNTU_VERSION) \
	  --build-arg VDO_FORMAT=$(VDO_FORMAT) \
	  --target export \
	  --output type=local,dest=$(OUTPUT_DIR) \
	  .

clean:
	rm -rf $(OUTPUT_DIR)
