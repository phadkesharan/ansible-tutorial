## Password based ssh connection is not recommended in Production

## So Use SSH key 

1. Generate new ssh key at ~/.ssh/custom_key: `ssh-keygen -t rsa -b 4096`

2. Copy key into the host: `ssh-copy-id username@managed_node_ip`

3. Update inventory file 


```
node1 ansible_host=managed_node_ip ansible_user=username ansible_ssh_private_key_file=/home/sharanphadke/.ssh/custom_key

```