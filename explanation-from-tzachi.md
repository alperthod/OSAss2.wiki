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
* kstack (assigned with kalloc [look at fork to see example])
* t_state;
* chan;
* proc p;
* tid (globally is best);
* pointer to trapframe;
* context pointer;

*add implementations to pinit (function that executes once onxv6 startup)*
