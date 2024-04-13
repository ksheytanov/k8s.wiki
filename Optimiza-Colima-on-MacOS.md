By default colima spins up a full VM using qemu for virtualization. This guarantees 100% compatibility but is a little slower.

To optimiz you can try switching to Apple native virtualization by running:

```
colima start --arch x86_64 --vm-type vz
```

NOTE: You may need to switch the arch parameter based on your processor.



