## Intro
---
This file will contain all the logging for the non-trivial parts of the OS. This is just for tracing back why certain parts as it is and other design decisions taken, if any. As always, this is a learning project so i can't be sure if this note is understandable by others. 
Format of this devlog depending on type of subsections:-
- **Design:** Question/answer format shaping the decisions for a subsystem.
- **Setup:** Steps and description of what was done and why it was done.
- **Notes**: Small stuff that i learnt the hard way.
## Notes
---
- Page directory and tables ALWAYS hold physical address. Should convert to virtual address before doing shenanigans with it.
- when doing pointer arithmetic, please cast the address to a `int`-like datatype instead of the struct as the addition or subtraction would add `sizeof(struct x)*k` bytes when adding `k`.
## Segmentation Setup
---
### Global Descriptor Table
Each entry stores a descriptor for a segment, describing its base, bounds, limit, privilege level required, access permissions for it, executable or not. Each entry is described as such
32 bits :-
![[Pasted image 20261006004332.png]]
64 bits:-
![[Pasted image 20261006004543.png]]
## PIC8259 to APIC setup
---
In the current setup, i required a timer interrupt for preemption purpose. After searching i found out that the modern setup uses APIC rather than PIC, used by my kernel which is old but still functional and my other things are made according to newer chips and techniques. Hence I migrated this as i intend to concurrency and multiprocessor stuff later on anyways.
- First disabled PIC altogether by masking all interrupts and removing keyboard ISR
- Enable APIC writing to the APIC_BASE MSR.
- Got LAPIC base addr and added to the pages
## Virtual Memory Manager
---
### Initial idea
- **$\geq$ 3GB**  => Kernel code, data and heap. Everything related to kernel will be here. Heap for allocating PCBs, page tables, page dirs, etc.
- $\lt$ **3GB** => Userspace code. Userspace will be loaded from virtual memory address 0x0. Actually, not exactly the first/0-th page. as that will be pointed to NULL.
### Final idea
- Kernel allocation -> Slab Allocator
- Userspace alocation -> mmap-like + structure not decided
### Dynamic memory allocation for kernel
Kernel is fixed from 3GB+. Kernel stack is accounted for in the image kernel. This will be divided when context switching but not now. Heap is from the end of this fixed region.
Initial ideas: 
- freelist from the heap area of the kernel
	- Probably easy to implement but not very efficient in terms of managing, atleast for a kernel
- Slab allocator
	- Not easy to implement but kinda efficient at managing; atleast more efficient than a free list as object sizes are generally fixed.
**Current basic idea**: Slab-like allocator.
**Initial Design:**
- Slabs are one whole page.
- Each object is connected via a linked list. This list helps in finding the free objects. (only for more than 1 object per slab.)
	**WHY**: Initial idea was to have an offset array, but this list can be used as a stack, for freed objects  
- Metadata for the slabs can either be stored in the page if more than one object can be stored in a page. otherwise, handle it via the cache itself. Although this will result in internal fragmentation for object sizes $\approx 500$B  or more.
- Cache handles three two list, one for slabs in use (`slab_use`) and one for free slabs (`slab_free`). Full slabs will be removed from the `slab_use`. Whenever a slab has at least one free slab, it is added back on top of the `slab_use` list as this page has the most chances of being present in the CPU cache.
	**WHY**: Linux uses three lists but I don't see an use for more than two lists yet.
**Changes from initial plan**
- Linked list is inefficient for finding free objects as objects and object counts for an object is fixed. New choice is offset array which functions like a stack with a small front indicator.
- back to linked list where the free object itself holds the next pointer
- Change whole system to demand paging instead of eager paging, for arbitrary dynamic allocation.
- 2 lists to 3 list for easier tracking of full -> partial transition for slabs.
**Algorithms**
- Initialization
	- Options -> simple allocator for the initial cache and go from there *or* hardcoded initial allocation.
	- Easier: hardcoded initial allocation, atleast for the metadata things (cache description).
- make new cache (done)
	1. get memory
	2. instantiate with required size.
	3. return the metadata object, for handling.
- Increase size of cache (add slabs)
	1. map virtual memory area.
	2. instantiate slab like a linked list.
	3. add slab to the `slab_free` list.
- Get object(s) from slab
	1. go into `slab_use` list and get top object using the freelist based stack.
	2. if no slab in `slab_use`, go to `slab_free`, get object from a slab and add the slab to the `slab_use` list.
	3. if no slab in `slab_free`, increase cache size and then get object from the cache
	4. return virtual address
- Mapping object to page
	1. Get free area from flat list
	2. map the slab to the free area.
- Freeing object
	1. Add to freelist stack.
	2. If the slab was full previously, add the slab back to the `slab_use` list.
	3. If the slab became empty/had no object in use, add the slab back to the `slab_free` list.
- Freeing a slab
	1. Only to be done in case of memory crunch. 
	2. Free the page pointing to the slab from virtual memory allocation.