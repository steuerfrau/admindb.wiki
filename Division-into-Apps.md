
    itservice (itservice, group, distribution, type)
      medneo_specific (center_requirement)
      systems (computer, container, virtual_machine, landspace)
        hardware (cpu, nic, disk, mainboard, ...)
          linux_storage (harddisk, partition, sw_raid, luks_crypt, lvm_vg, lvm_lv, drbd, filesystem)
            backups ()
       operatingsystem (init_service, network_service, version)
      staff (define responsibilities for itservices, systems and documentation)