# Cheatsheet

## Minimal Entrypoint (Linux x64)

```go
== default ==
{
};

linux_exit : asm(edi : s32 ->)
{
	mov rax, 60
	syscall
};

$entrypoint $bare
_init : func(-> v0)
{
	// code goes here...
	linux_exit(0);
};
```

## Standard Entrypoint (Linux x64)

```go
== default ==
{
};

linux_exit : asm(edi : s32 ->)
{
	mov rax, 60
	syscall
};

collect_args_linux : asm(_ : u64 weak, _ : u64 weak, _ : u64 weak ->)
{
	// [rsp] = argc
	mov $0, QWORD PTR [rsp]
	// [rsp + 8] = argv + 0
	lea rax, QWORD PTR [rsp + 8]
	mov $1, rax
	// [rsp + 16 * (argc * 8)] = envp
	lea rax, QWORD PTR [rsp + 16]
	mov rbx, $0
	shl rbx, imm8 3
	add rax, rbx
	mov $2, rax
};

$entrypoint $bare
_init : func(-> v0)
{
	// optional: make these global variables instead for easy access.
	argc : s64 mut;
	argv : u8?? mut;
	envp : u8?? mut;
	collect_args_linux(ref argc, ref argv, ref envp);

	// code goes here...

	linux_exit(0);
};
```

## Syscall Wrappers (Linux x64)

```go
syscall0 : asm(rax : u64 weak, rcx : clobber, r11 : clobber -> rax : u64 weak)
{
	syscall
};

syscall1 : asm(rax : u64 weak, rdi : u64 weak, rcx : clobber, r11 : clobber -> rax : u64 weak)
{
	syscall
};

syscall2 : asm(rax : u64 weak, rdi : u64 weak, rsi : u64 weak, rcx : clobber, r11 : clobber -> rax : u64 weak)
{
	syscall
};

syscall3 : asm(rax : u64 weak, rdi : u64 weak, rsi : u64 weak, rdx : u64 weak, rcx : clobber, r11 : clobber -> rax : u64 weak)
{
	syscall
};

syscall4 : asm(rax : u64 weak, rdi : u64 weak, rsi : u64 weak, rdx : u64 weak, r10 : u64 weak, rcx : clobber, r11 : clobber -> rax : u64 weak)
{
	syscall
};

syscall5 : asm(rax : u64 weak, rdi : u64 weak, rsi : u64 weak, rdx : u64 weak, r10 : u64 weak, r8 : u64 weak, rcx : clobber, r11 : clobber -> rax : u64 weak)
{
	syscall
};

syscall6 : asm(rax : u64 weak, rdi : u64 weak, rsi : u64 weak, rdx : u64 weak, r10 : u64 weak, r8 : u64 weak, r9 : u64 weak, rcx : clobber, r11 : clobber -> rax : u64 weak)
{
	syscall
};

// example: 'mmap'
linux_mmap : func(addr : v0? weak, length : u64, prot : s32, flags : s32, fd : s32, offset : s64 -> v0? weak)
{
	return syscall6(9, addr@u64, length, prot, flags, fd, offset);
};
```
