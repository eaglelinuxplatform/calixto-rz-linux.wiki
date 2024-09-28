## 1. Host System Requirements

> **Linux Kernel tested on Host machine versions**

   | Linux Kernel | Host |
   | :--- | :--- |
   | 5.10.131 | `Ubuntu 18.04` |

> **Ensuring the git installed in host machine**  
 
    sudo apt-get install git
      
> **Create work directory** 
    
    mkdir calixto_workdir && cd calixto_workdir    

>[!Note]
>
>Select the required `LINUX-VERSION` variable from the table and use it in the repository clone commands. 

   | `LINUX-VERSION` |
   | :--- | 
   | 5.10.131 |
      
> **Clone Linux Sources**

    git clone -b {LINUX-VERSION} https://github.com/eaglelinuxplatform/calixto-rz-linux.git
      
> **Install toolchain and compiler**
   
* [RZ-toolchain](https://bitbucket.org/calixtolinuxplatform/calixto-rzg2-toolchain/wiki/Home)

## 2. Toolchain Settings

> **Setting up toolchain and compiler for the build**

    source /opt/poky/3.1.17/environment-setup-aarch64-poky-linux

## 3. Build Kernel

> **Select the Kernel configuration**

>[!Note]
>
>Select the required `LINUX-DEFCONFIG` variable from the table and use it in the make command. 

   | `LINUX-DEFCONFIG` | Target MPU |
   | :--- | :--- | 
   | rzg2l_calixto_default_defconfig | RZ/G2L |
   | rzv2l_calixto_default_defconfig | RZ/V2L |

>
    
    cd calixto_workdir/calixto-rz-linux
>
    make {LINUX-DEFCONFIG}
   
> **Initiate build process**
    
    make
 
## 4. Build Outputs

> **Kernel Image and DTB files are available on respective locations**
  
   | File | Location | Description |
   | :--- | :--- | :--- |
   | Image| `arch/arm64/boot/` | Kernel image |
   | rzg2l-calixto-versa_1GB.dtb | `arch/arm64/boot/dts/renesas/` | dtb file for RZG2L-VERSA-SOM, 1GB RAM |
   | rzg2l-calixto-versa_2GB.dtb | `arch/arm64/boot/dts/renesas/` | dtb file for RZG2L-VERSA-SOM, 2GB RAM |
   | rzg2l-calixto-optima_1GB.dtb | `arch/arm64/boot/dts/renesas/` | dtb file for RZG2L-OPTIMA-SOM, 1GB RAM |
   | rzg2l-calixto-optima_2GB.dtb | `arch/arm64/boot/dts/renesas/` | dtb file for RZG2L-OPTIMA-SOM, 2GB RAM |
   | rzv2l-calixto-versa_1GB.dtb | `arch/arm64/boot/dts/renesas/` | dtb file for RZV2L-VERSA-SOM, 1GB RAM |
   | rzv2l-calixto-versa_2GB.dtb | `arch/arm64/boot/dts/renesas/` | dtb file for RZV2L-VERSA-SOM, 2GB RAM |
   | rzv2l-calixto-optima_1GB.dtb | `arch/arm64/boot/dts/renesas/` | dtb file for RZV2L-OPTIMA-SOM, 1GB RAM |
   | rzv2l-calixto-optima_2GB.dtb | `arch/arm64/boot/dts/renesas/` | dtb file for RZV2L-OPTIMA-SOM, 2GB RAM |

## 5. Modify the Linux Kernel

> **Use the Menuconfig tool to add or remove drivers from the kernel**
    
    make menuconfig

> **Modify the node details in the appropriate DTS file**
  
   | File | Location | Description |
   | :--- | :--- | :--- |
   | rzg2l-calixto-versa_1GB.dts | `arch/arm64/boot/dts/renesas/` | dts file for RZG2L-VERSA-SOM, 1GB RAM |
   | rzg2l-calixto-versa_2GB.dts | `arch/arm64/boot/dts/renesas/` | dts file for RZG2L-VERSA-SOM, 2GB RAM |
   | rzg2l-calixto-optima_1GB.dts | `arch/arm64/boot/dts/renesas/` | dts file for RZG2L-OPTIMA-SOM, 1GB RAM |
   | rzg2l-calixto-optima_2GB.dts | `arch/arm64/boot/dts/renesas/` | dts file for RZG2L-OPTIMA-SOM, 2GB RAM |
   | rzv2l-calixto-versa_1GB.dts | `arch/arm64/boot/dts/renesas/` | dts file for RZV2L-VERSA-SOM, 1GB RAM |
   | rzv2l-calixto-versa_2GB.dts | `arch/arm64/boot/dts/renesas/` | dts file for RZV2L-VERSA-SOM, 2GB RAM |
   | rzv2l-calixto-optima_1GB.dts | `arch/arm64/boot/dts/renesas/` | dts file for RZV2L-OPTIMA-SOM, 1GB RAM |
   | rzv2l-calixto-optima_2GB.dts | `arch/arm64/boot/dts/renesas/` | dts file for RZV2L-OPTIMA-SOM, 2GB RAM |

  