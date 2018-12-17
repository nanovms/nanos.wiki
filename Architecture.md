This page is intended to describe the architecture.

It describes where we are at now and where we'd like to be.

(Note from Will: I'm collecting various snippets of e-mails and notes about various parts of the kernel and programming patterns / coding style used along the way. This will be a jumbled mess until ironed out into either documentation or whitepaper format. And much of this will be in flux, anyway, but it should help one get up and going without having to repeat things on the list, IRC, issues or PR...)

# System calls and thread blocking

e-mail from original author:
> each suspended thread has a context, which is its register file. use of the 'current' global
> arises from the maybe misplaced desire to have compatible syscall function signatures. in any
> case, when the syscall is started, 'current' is the context associated with the thread that
> made the call.

> thread_wakeup() takes any context and puts in on the run queue.

> when a thread is actually run, it ends up in x86_64/crt0.s:frame_return. this restores
> the live processor context from the canned context.

> the part thats maybe particularily confusing is that (in order to try to preserve
> user-like signatures), the actual syscall trap function (x86_64/crt0.s:sycall_enter)
> will take the value of a normal return (in rax), and put in into the context before calling
> frame_enter. in reality, because syscalls dont assume everything is saved this path could be
> somewhat faster. so we have 2 cases:


>  direct return - the syscall function gets dispatched, and whatever it returns gets returned
>    to the user

>  deferred return - the syscall enters runloop(). this discards the entire call context from
>    the point of the syscall trap. the current thread needs to be stashed somewhere to be restores
>    (likely in a closure). the return value from the syscall goes in RAX slot of the context.
>    when its time to actually return, put the t->run closure on the run queue

