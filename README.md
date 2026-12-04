# CORD-FLOW

The PacketCord network programming SDK.

## Example application
Iniside the *apps* directory.

## Build (default)
```bash
git clone https://github.com/packetcord/cord_sdk.git
cd cord_sdk
mkdir build && cd build
cmake ..
make
```

## Build (with DPDK support)
```bash
git clone https://github.com/packetcord/cord_sdk.git
cd cord_sdk
mkdir build && cd build
cmake .. -DENABLE_DPDK_DATAPLANE=ON --fresh
make
```

## Build (with XPD and eBPF support)
```bash
git clone https://github.com/packetcord/cord_sdk.git
cd cord_sdk
mkdir build && cd build
cmake .. -DENABLE_XDP_DATAPLANE=ON -DENABLE_EBPF=ON --fresh
make
```
