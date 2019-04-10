## what remains in proc is:
* sz;
* pid;
* pgdir;
* parent;
* killed; 
* threads;
* state;
* cwd;
* name;
* spinlock (for the threads optimization) [especially when using **grow_proc**

switchuvm(struct proc *p) -> switchuvm(struct thread *t) (change implementation to give kstack)

## what the thread gets:
* kstack (assigned with kalloc [look at fork to see example]), when cleaned should be assigned to 0.
* t_state;
* chan;
* proc p;
* tid (globally is best);
* pointer to trapframe;
* context pointer;

*add implementations to pinit (function that executes once onxv6 startup)*

### when a process dies:

he does exit, and wait from another process should clean him up

## add lock for exec

## remove killed from thread

## add safe_malloc and safe_free to umalloc.c that uses lock

### what happens if one thread exits when there are other threads.


* use proc lock to set proc state to EXITING and iterate threads, if all threads terminated- we can exit.
* if there are un-terminated threads, send exiting thread to sleep on proc lock.
* when reaches trap.c- if process state is Exiting exit() (with cases- wake up first exiting thread which will check again).
* in trap- add check to see if proc is exiting
* in sleep (proc.c)  449-450
```
pushcli()

release(&ptable.lock);

    acquire(lk);

popcli()
```

in order to avoid interrupts.

## in case exec and exit are called at the same time:
in exec.c line 89- add goto bad