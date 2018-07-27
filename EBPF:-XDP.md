To access network traffic at the lowest possible layer, XDP probes can be used
(eXpress Data Path). These run in the network driver namespace, and can only
access inbound traffic, therefore they are ideal for packet filtering.

XDP probes can use the `perf` infrastructure to send events to the userspace,
and can make decisions about every individual data link layer packet whether to
accept or reject.

The packet buffer here is mapped into the eBPF address space, so it is possible
to directly access the `data` pointers in the context structure.

However, every data access needs to be verified statically. This means that the
BPF verifier will check the program during load time for possible unchecked
memory access, and will reject it if every single read is not accounted for.
E.g. accessing a `u8` will require checking if `ctx->data + 1 > ctx->data_end`,
while `u16` will require a `ctx->data + 2 > ctx->data_end` check, and so on.
