Installation is a pretty straightforward process:

1. Download the files for our latest release from our release page (`bzImage` and `vmlinux`);
2. Save it to an accessible folder (ex.: `C:\`);
3. Create a `.wslconfig` file in your user directory with the following content:

```
[wsl2]
kernel = C:/bzImage
kernelCommandLine= mitigations=off
```

**ATTENTION:** Disabling mitigations for the guest kernel can be **DANGEROUS**. If you don't want to have them disabled at the cost of performance, remove the `kernelCommandLine` line from your file.

4. Shutdown all your WSL2 instances using `wsl --shutdown`

5. Start you instances back and they should be running on the new kernel. To check it run `uname -a` on your instance and the kernel version should end in `-clang13`.