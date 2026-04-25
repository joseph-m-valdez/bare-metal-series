# Bare Metal Programming Series - Blink to Bootloader

## Building

```bash
# First time / after cloning
git submodule update --init
cd libopencm3 && make && cd ..

# Build firmware
cd app && make
```
