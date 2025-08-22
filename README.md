# CS745 Project - Heap Exploitation

The proof of concept of the following heap exploitation techniques (all of which work on the latest glibc version at the time of writing) are covered in this project:
1. **First Fit (Not an expolitation technique):** This POC just demonstrates glibc malloc's "first-fit" behaviour.
2. **Fastbin Dup:** This POC tricks the glibc malloc into returning an allocated pointer in the heap by abusing the fastbin freelist.
3. **Unsafe Unlink:** This POC exploits `free()` on a corrupted heap chunk to form an arbitrary write primitive.
4. **Largebin Attack:** This POC exploits the overwrite of a freed chunk in the largebin freelist to write to an arbitray address.
5. **House of Spirit:** This POC frees a fake fastbin chunk to get the glibc malloc to return an almost arbitray pointer.