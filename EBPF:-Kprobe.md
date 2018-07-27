Kprobes and kretprobes are used for tracing entry points and exit points of
in-kernel functions, respectively.

In many cases, kprobes and kretprobes need to work in conjunction, because
there's not total visibility to the function arguments and return values. In
practice, this means that a kprobe would store some function state (e.g.
function arguments) in a map, a kretprobe would load it, then extend it with
e.g. the return value of the function before using a perf map to push the entire
payload to user space.

Kprobe-type eBPF modules need to use the kernel's `perf `infrastructure to
communicate with userspace.

Since the stack space is limited, and every memory access inside the BPF VM
needs to go through a translation layer, careful memory management is necessary.
It is required to use the `bpf_probe_read` call to read memory from the kernel
address space.

To access the function execution details, the `PT_REGS_*` macros can be used.
`PT_REGS_PARM1` would retrieve the first argument to the traced function in a
kprobe, while `PT_REGS_RC` will be able to access the return code of the
function in a kretprobe.

