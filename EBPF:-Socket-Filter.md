Socket filters are fairly different from [kprobes](./EBPF:-Kprobe) or
[XDP](./EBPF:-XDP) modules. They attach to a network interface, but unlike XDP
modules, they can access both transmit and receive events.

Unlike both XDP or kprobes, they cannot use the `perf` infrastructure to
communicate with userspace, and opening a dedicated `SOCK_RAW` socket is
necessary. The eBPF module will then select the data link frames to be forwarded
to userspace.

Classic eBPF VM restrictions, like stack space and instruction count still
apply, but memory access is yet again different. The three magic calls that can
be used here are `load_byte`, `load_half`, and `load_word` to load a byte, 2
bytes, or 4 bytes, respectively.
