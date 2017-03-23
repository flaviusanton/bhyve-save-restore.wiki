Welcome to the bhyve-save-restore wiki!

### This repo will never be updated. I do further development on this one (bhyve-save-restore branch): https://github.com/flaviusanton/freebsd/tree/bhyve-save-restore

This project is still in its infancy state. As of now, you can checkpoint and restore VMs with only 1 vCPU and less than 3GB of RAM. In addition, it was only tested with VMs booted from a ramdisk to avoid issues related to disk state.

## Getting Started
### Compile everything
   `make buildkernel -j9 && make installkernel && make buildworld -j9 && make installworld`

### Build a ramdisk
   1. `curl http://swarm.cs.pub.ro/~fanton/ramdisk.mtree > ramdisk.mtree`
   1. `makefs -t ffs -B little -o optimization=space -o version=1 ramdisk.img ramdisk.mtree`

### Prepare bootdir
   1. `mkdir -p bootdir/boot && cp -r /boot/* bootdir/.`
   1. `cp ramdisk.img bootdir/boot/`
   1. Edit `bootdir/boot/loader.conf` such that it contains the following lines:
        
      ```
         rd_load="YES"
         rd_name="/boot/ramdisk.img"  
         rd_type="md_image"  
         rootdev="/dev/md0"
      ```

### Boot and run a VM
   1. `bhyveload -c stdio -m 512M -h bootdir/ rd_vm`
   1. `bhyve -c 1 -m 512M -H -A -s 0,lpc -lcom1,stdio rd_vm`

### Checkpoint the running VM
   1. `bhyvectl --checkpoint checkpoint.data --vm rd_vm`

### Restore a VM (make sure a VM with the same name doesn't already exist)
   1. `bhyveload -c stdio -m 512M -h bootdir/ rd_vm`
   1. `bhyve -c 1 -m 512M -H -A -s 0,lpc -lcom1,stdio -r checkpoint.data`