# Deploying and Scaling an Azure Virtual Machine Scale Set with Azure CLI

## Objective

Create a virtual machine scale set in Flexible orchestration mode with Azure CLI, scale its capacity out, and manage the instance lifecycle by stopping, deallocating, and starting instances.

## Resources Created

- Virtual machine scale set `myScaleSet` in East US, Standard B2s, Ubuntu 22.04 LTS, Flexible orchestration mode
- Instances `myScaleSet_7a500c3e`, `myScaleSet_87a9f4db`, and `myScaleSet_ed70ab23`
- Load balancer `myScaleSetLB` with public IP address `myScaleSetLBPublicIP`
- Virtual network `myScaleSetVNET` with address space `10.0.0.0/16` and subnet `myScaleSetSubnet` (`10.0.0.0/24`)
- Network security group `myScaleSetNSG` with an inbound SSH rule on port 22
- Network interfaces and OS disks for the scale set instances

![Resource group resources](images/01-resource-group-resources.png)

## Implementation

### 1. Create the virtual machine scale set

Created `myScaleSet` with Azure CLI in Flexible orchestration mode, using Standard B2s instances, the Ubuntu 22.04 LTS image, generated SSH keys, and Standard LRS storage.

![Create virtual machine scale set](images/02-create-virtual-machine-scale-set.png)

### 2. List the initial instances

Listed the virtual machines in table format to confirm the first two instances, `myScaleSet_7a500c3e` and `myScaleSet_87a9f4db`, in East US.

![List initial instances](images/03-list-initial-instances.png)

### 3. Scale out the capacity

Scaled `myScaleSet` out to a capacity of 3 instances with Azure CLI.

![Scale out capacity](images/04-scale-out-capacity.png)

### 4. Verify the scaled instances

Listed the virtual machines again and confirmed the third instance, `myScaleSet_ed70ab23`, alongside the existing two instances.

![List scaled instances](images/05-list-scaled-instances.png)

### 5. Stop the scale set instances

Stopped the scale set instances with Azure CLI. The instances showed a Stopped status in the Azure Portal.

![Stop scale set instances](images/06-stop-scale-set-instances.png)

### 6. Deallocate an instance

Deallocated instance `myScaleSet_7a500c3e` to release its compute resources. Its status changed to Stopped (deallocated).

![Deallocate instance](images/07-deallocate-instance.png)

### 7. Start the scale set instances

Started `myScaleSet` again with Azure CLI to return the instances to a Running state.

![Start scale set instances](images/08-start-scale-set-instances.png)

## Validation

The instance list confirmed three instances after scaling out, the portal showed the instances Stopped after the stop operation and Stopped (deallocated) for the deallocated instance, and all three instances returned to Running with Succeeded provisioning state after the start operation.

## Key Learnings

- Creating a Flexible orchestration virtual machine scale set with Azure CLI
- Scaling scale set capacity out and verifying the new instance
- Load balancer, virtual network, and network security group resources created with a scale set
- Stopping, deallocating, and starting scale set instances
