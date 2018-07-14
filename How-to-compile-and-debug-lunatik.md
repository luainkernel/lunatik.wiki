# How to compile and debug lunatik

To compile lunatik as a module and use GDB debug, we first need to clone this [repo](https://github.com/luainkernel/lunatik) and [linux-kernel-module-cheat](https://github.com/cirosantilli/linux-kernel-module-cheat). Then,

1. Modifiy `linux-kernel-module-cheat/kernel_module/external.mk`. Replace `YOUR_LUNATIK_PATH` with your actual lunatik path
  
  ```shell
  ################################################################################
  #
  # kernel_module
  #
  ################################################################################

  KERNEL_MODULE_VERSION = 1.0
  KERNEL_MODULE_SITE = YOUR_LUNATIK_PATH
  KERNEL_MODULE_SITE_METHOD = local

  KERNEL_MODULE_MODULE_MAKE_OPTS += CONFIG_LUNATIK=m CONFIG_LUADATA=y CONFIG_LUNATIK_POC=y CONFIG_LUAPROC=y

  ifeq ($(BR2_PACKAGE_EIGEN),y)
    KERNEL_MODULE_DEPENDENCIES += eigen
  endif
  ifeq ($(BR2_PACKAGE_LIBDRM),y)
    KERNEL_MODULE_DEPENDENCIES += libdrm
  endif
  ifeq ($(BR2_PACKAGE_OPENBLAS),y)
    KERNEL_MODULE_DEPENDENCIES += openblas
  endif

  define KERNEL_MODULE_BUILD_CMDS
    # $(MAKE) -C '$(@D)/user' $(TARGET_CONFIGURE_OPTS) \
    #   BR2_PACKAGE_EIGEN="$(BR2_PACKAGE_EIGEN)" \
    #   BR2_PACKAGE_LIBDRM="$(BR2_PACKAGE_LIBDRM)" \
    #   BR2_PACKAGE_OPENBLAS="$(BR2_PACKAGE_OPENBLAS)" \
    # ;
  endef

  define KERNEL_MODULE_INSTALL_TARGET_CMDS
    # The modules are already installed by the kernel-module package type
    # under /lib/modules/**, but let's also copy the modules to the root
    # for insmod convenience.
    #
    # Modules can be still be easily inserted with "modprobe module" however.
    $(INSTALL) -D -m 0655 $(@D)/*.ko '$(TARGET_DIR)'
    $(INSTALL) -D -m 0655 $(@D)/socket/examples/*.lua '$(TARGET_DIR)'
    # $(INSTALL) -D -m 0755 $(@D)/user/*.out '$(TARGET_DIR)'
  endef

  $(eval $(kernel-module))
  $(eval $(generic-package))
  ```

2. open a terminal under `linux-kernel-module-cheat` directory and execute `./configure && ./build`

3. After building finishes, execute `./run`. Then in another shell, run: `./rungdb`

  More detailed information about `rungdb`, please see https://github.com/cirosantilli/linux-kernel-module-cheat#2-gdb-step-debug