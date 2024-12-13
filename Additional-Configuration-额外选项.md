Configurable Option [OPTIONAL]
You can add the Configurable Options as per your requirements or exclude one or more of the options below if you do not need it.

iso
num_ips
num_ips_int
num_ips6
num_ips6_subnet
ippoolid
space
ram
swapram
bandwidth
cores
network_speed
control_panel
server_group
recipe
total_iops_sec
read_bytes_sec
write_bytes_sec
cpu_percent
admin_managed
rdp
Additional Params : (Since 3.0.0+)

If these parameters are added as configurable option then VM(s) will be created with Plan Value + Configurable option value.
For e.g. If VPS plan has space defined as 5GB and additional_space configurable option is added as 20GB, and while ordering if this 20GB option is selected, then VM will be created with 25GB.
You can use the following parameters as additional param :

additional_ram
additional_space
additional_bandwidth
additional_cores
additional_num_ips
additional_num_ips_int
additional_num_ips6
additional_num_ips6_subnet
Other Advance Configurable Options

hostname
swapram
virtio
nic_type
vif_type
osreinstall_limit
kvm_cache
io_mode
iso - ISO
sec_iso - Secondary ISO
mgs - Media Groups (NOTE : Put ID of the Media Group for this configurable option.
You can get it from Virtualizor Admin panel-> Media -> Media Groups )
stid - Storage to use
ippoolid - IP Pool ID, for selecting IPs from particular IP Pool. (NOTE: You can specify multiple IP Pool Ids with comma separated)
dnsplid - Setting DNS Plans
Total I/Os per sec
Read Mega Bytes/s
Write Mega Bytes/s
topology_sockets
topology_cores
topology_threads
bpid - This is for assigning backup plans to the VPS. You can get the backup plan ID from Admin Panel -> List Backup Plans.
upload_speed - This option will help in upgrading/downgrading upload speed.
recipe - This is for recipe which you want to get executed when VM is provisioned. You can get the recipe ID from Admin panel -> Recipes -> List Recipes. You can set the recipe as 1|Recipe Name
ha - This option will help to create vps with HA enabled, assuming HA nodes are already configured.
Value of this option should be 1 to enable HA for the vps.