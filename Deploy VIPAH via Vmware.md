## Introduction
This document guides you on how to import the OVA file for VIP Authentication Hub.

## Prerequisites
- VMWare Workstation Pro or ESXi
- System resources:
  - 12 core CPU
  - 64GB RAM
  - 60GB Disk space

## Steps
1. **Download the OVA File**:
   - Download the `k3s-master-single.ova` from the provided Box link.

2. **Import the OVA File**:
   - Import the OVA file into your VMware platform.
   - Wait until the import is finished.

3. **Configure VMware Network**:
   - Ensure you have a NAT or HostOnly network with the subnet `192.168.10.0/24`.

4. **Start the VM**:
   - Start the VM.
   - Login with:
     - **Username**: `config`
     - **Password**: `password`

5. **Verify VM IP Address**:
   - Note that the VM has a static IP of `192.168.10.132`.
   - After logging in, run the following command to confirm the IP address:
     ```sh
     ip a
     ```
   - Ensure the IP address matches `192.168.10.132`.

6. **Check Pod Status**:
   - Run the following command to ensure all pods are in the running state:
     ```sh
     kp -n ssp
     ```

7. **Update /etc/hosts on Client Host**:
   - On your client host, update the `/etc/hosts` file with the following entries:
     ```sh
     192.168.10.244 ssp-215.demo-broadcom.com
     192.168.10.244 app-215.demo-broadcom.com
     ```

8. **Access Admin UI**:
   - Once everything is running, access the Admin UI at:
     [https://ssp-215.demo-broadcom.com/default/ui/v1/adminconsole](https://ssp-215.demo-broadcom.com/default/ui/v1/adminconsole)
   - Login with:
     - **Username**: `craiglink`
     - **Password**: `password`

9. **Test Sample App Access**:
   - Access the sample app at:
     [https://app-215.demo-broadcom.com/sample-app/](https://app-215.demo-broadcom.com/sample-app/)
   - Login with:
     - **Username**: `nbruce`
     - **Password**: `password`

10. **Remove Dummy Numbers**:
    - If you need to remove the dummy numbers, run the following command from your VM:
      ```sh
      ./7.Remove_Mobile_Number.sh
      ```

11. Import the postman collection file for testing the rest API. 
	1. Download the postman collection from box and import . 
	2. Run the setenv script to pull all the client id and secrets and set that to env variable. 