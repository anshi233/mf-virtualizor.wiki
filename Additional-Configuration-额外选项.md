# Configurable Option [OPTIONAL]

You can add the configurable options as per your requirements or exclude one or more of the options below if not needed.

## Basic Configurable Options
- **iso**
- **num_ips**
- **num_ips_int**
- **num_ips6**
- **num_ips6_subnet**
- **ippoolid**
- **space**
- **ram**
- **swapram**
- **bandwidth**
- **cores**
- **network_speed**
- **control_panel**
- **server_group**
- **recipe**
- **total_iops_sec**
- **read_bytes_sec**
- **write_bytes_sec**
- **cpu_percent**
- **admin_managed**
- **rdp**

---

## Additional Parameters (Since 3.0.0+)
If these parameters are added as configurable options, VMs will be created with the **Plan Value** + **Configurable Option Value**.

**Example:**  
If a VPS plan has `space` defined as **5GB** and an `additional_space` configurable option is set to **20GB**, selecting this option during ordering will create a VM with **25GB**.

### Supported Additional Parameters
- **additional_ram**
- **additional_space**
- **additional_bandwidth**
- **additional_cores**
- **additional_num_ips**
- **additional_num_ips_int**
- **additional_num_ips6**
- **additional_num_ips6_subnet**

---

## Other Advanced Configurable Options
- **hostname**
- **swapram**
- **virtio**
- **nic_type**
- **vif_type**
- **osreinstall_limit**
- **kvm_cache**
- **io_mode**
- **iso** - ISO
- **sec_iso** - Secondary ISO
- **mgs** - Media Groups  
  *(Specify the Media Group ID. Obtain this ID from Virtualizor Admin Panel → Media → Media Groups)*
- **stid** - Storage to use
- **ippoolid** - IP Pool ID  
  *(Specify multiple IP Pool IDs separated by commas)*
- **dnsplid** - Setting DNS Plans
- **Total I/Os per sec**
- **Read MegaBytes/s**
- **Write MegaBytes/s**
- **topology_sockets**
- **topology_cores**
- **topology_threads**
- **bpid** - Backup Plan ID  
  *(Obtain from Admin Panel → List Backup Plans)*
- **upload_speed** - Adjust upload speed.
- **recipe** - Specify recipes for VM provisioning.  
  *(Obtain Recipe ID from Admin Panel → Recipes → List Recipes. Set as `1|Recipe Name`)*  
- **ha** - Enable HA for VPS.  
  *(Set the value to **1** to enable HA, assuming HA nodes are preconfigured.)*