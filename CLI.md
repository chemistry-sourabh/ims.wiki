#BMI CLI Documentation

This Doc gives Documentation for all the CLI commands.

***
#pro

This command provisions a node with an image. It also connects the node to a VLAN.

    Usage: bmi pro PROJECT NODE IMG NETWORK NIC

###Arguments List

    PROJECT = The Name of the user's HIL Project.
    NODE    = The Name of the node to provision. The Node should be registered in HIL.
    IMG     = The Name of the Image to provision
    NETWORK = The Name of the Network to connect the node to. The Network should exist in HIL.
    NIC     = The Name of the NIC to connect. The NIC should be registered in HIL.

###Example

    bmi pro bmi_infra node-100 centos-7.0 test-provision eth0
    [Success or An Error]

***
#dpro

This command deprovisions a node. It also disconnects the node from the network.

    Usage: bmi dpro PROJECT NODE NETWORK NIC

###Arguments List

    PROJECT = The Name of the user's HIL Project.
    NODE    = The Name of the node to provision. The Node should be registered in HIL.
    NETWORK = The Name of the Network to connect the node to. The Network should exist in HIL.
    NIC     = The Name of the NIC to connect. The NIC should be registered in HIL.

###Example

    bmi dpro bmi_infra node-100 test-provision eth0
    [Success or An Error]

***
#showpro

This command shows the provisioned nodes

    Usage: bmi showpro PROJECT

###Arguments List

    PROJECT = The Name of the user's HIL Project.

###Example
    
    bmi showpro bmi_infra
    [Should Get Table]

***
#snap

This command has sub commands. Use this command to manipulate snapshots.

##create

This command can be used to create snapshots to preserve a node's state.

**Warning: The Node should be powered down to avoid corruption**

    Usage: bmi snap create PROJECT NODE SNAP_NAME

###Arguments List

    PROJECT = The Name of the user's HIL Project.
    NODE = The Name of the node to snapshot.
    SNAP_NAME = The Name of the New Snapshot.    
   
###Example

    bmi snap create bmi_infra node-100 new-snap

##rm

This command is used for deleting an existing snapshot

    Usage: bmi snap rm PROJECT SNAP_NAME

###Arguments List

    PROJECT = The Name of the user's HIL Project.
    SNAP_NAME = The Name of the Snapshot to delete.

###Example

    bmi snap rm bmi_infra old-snap

***
#sha_lkrn

This command is used to get the SHA1 of the ipxe.lkrn.

    Usage: bmi sha_lkrn PROJECT

###Arguments List

    PROJECT = The Name of the user's HIL Project.

***
#sha_ipxe

This command is used to get the SHA1 of the <node>.ipxe.

    Usage: bmi sha_ipxe PROJECT NODE

###Arguments List

    PROJECT = The Name of the user's HIL Project.
    NODE = The Name of the Node whose ipxe file should be hashed