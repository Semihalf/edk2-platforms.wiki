Experimental build r20211112
----------------------------
URL: [flash-image-a8k-mcbin.bin](builds/flash-image-a8k-mcbin.bin_exp_r20211112)

md5sum: 186660529e1f8b0de699b83a9e40c666  

URL: [flash-image-CEx7.bin](builds/flash-image-CEx7.bin_exp_r20211112)

md5sum: 8c250a62114cbe13e61730ecb226087f  

Extra features:
---------------

* AMD GOP driver for ARM64 included
* PCIE mmio64 regions extended to 8GiB
* Extra device configuration menu added for disabling ECAM workaround
  (MacchiatoBin only) - useful for booting FreeBSD (it implements the
  necessary quirk for ACPI) or when using endpoints that are capable of
  proper CFG0 filtering. 

Public and open source compontents' baselines:
----------------------------------------------
https://github.com/semihalf-wojtas-marcin/edk2-platforms/commit/1d6ba2e0bc611677acbfb2bb17e9399461b5cb32  
https://github.com/semihalf-wojtas-marcin/edk2/commit/adb510e31acb4815b3d20b66711ff4b376ebf358  
https://github.com/semihalf-wojtas-marcin/arm-trusted-firmware/commit/784a78219328cb3eae5c79b2d4a93dfa63709bad  
https://github.com/MarvellEmbeddedProcessors/mv-ddr-marvell/commits/master (commit 5d41a995637de1dbc93f193db6ef0c8954cab316)  
https://github.com/MarvellEmbeddedProcessors/binaries-marvell/commits/binaries-marvell-armada-SDK10.0.1.0
