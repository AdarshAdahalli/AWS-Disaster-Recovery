# AWS EBS backup and disaster recovery

I simulated a server outage by stopping an Amazon Linux EC2 instance. I restored its 5 GiB data disk from an EBS snapshot, mounted the restored disk read-only on a second instance and verified **4 of 4 sample files** against their original SHA-256 checksums.

## Architecture

```mermaid
flowchart LR
  A[Primary EC2] --> B[5 GiB ext4 data volume]
  B -->|Snapshot| C[EBS snapshot]
  C -->|Restore| D[New 5 GiB volume]
  D -->|Read-only mount| E[Recovery EC2]
  E --> F[4 checks passed]
```

Both instances had their own 8 GiB root disks. I backed up only the data disk. This exercise tested manual file recovery from one point in time. It did not test automatic failover or full operating system recovery.

## How to reproduce the lab

### 1. Prepare the primary server

In Mumbai (ap-south-1), launch an Amazon Linux 2023 t3.micro instance named Primary-Server. For browser SSH using public IPv4, use a public subnet and allow inbound TCP 22 from the regional EC2 Instance Connect prefix list. Create an encrypted 5 GiB gp3 volume in the instance's Availability Zone and attach it.

**Troubleshooting from my lab** — Browser SSH initially failed. I added the IPv4 source `com.amazonaws.ap-south-1.ec2-instance-connect` to the security group and successfully connected as `ec2-user`.

### 2. Identify and mount the empty disk

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,SERIAL
sudo file -s /dev/nvme1n1
```

Compare the serial with the new volume ID in EC2. Device names can change. Replace the example path if necessary. A result of `data` alone does not prove the disk is empty.

**Format only a confirmed new, empty lab disk. Formatting destroys existing data. Never format the root disk or the restored disk.**

```bash
sudo mkfs.ext4 /dev/nvme1n1
sudo mkdir -p /data
sudo mount /dev/nvme1n1 /data
findmnt --mountpoint /data
```

Confirm the expected disk is mounted before writing files.

### 3. Create sample records and save fingerprints

```bash
sudo chown ec2-user:ec2-user /data
mkdir /data/CompanyData
cd /data/CompanyData || exit 1
printf '%s\n' '101 Rahul Cloud Engineer' '102 Priya DevOps Engineer' '103 Arjun Software Developer' > employees.txt
echo "Company Financial Report 2026" > finance.txt
echo "AWS Cloud Infrastructure Project" > project.txt
echo "Confidential Company Documents - Sample" > documents.txt
sha256sum *.txt > checksums.sha256
cat checksums.sha256
cd ~
sync
sudo umount /data
lsblk
```

### 4. Take a snapshot and simulate the outage

1. Confirm the data disk has no mount point. In EC2, select the 5 GiB volume and choose **Actions → Create snapshot**.
2. Wait for **Completed**, then stop Primary-Server. Keep the original volume intact.
3. Launch Recovery-Server with Amazon Linux 2023. From the snapshot, create a new gp3 volume in the recovery instance's Availability Zone.
4. Attach the new volume to Recovery-Server and connect to that instance.

### 5. Verify the restored files

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,SERIAL
```

Check the restored volume ID and confirm the disk already contains ext4. If the filesystem is missing, stop and recheck the snapshot and device selection.

```bash
sudo mkdir -p /recovery
sudo mount -o ro /dev/nvme1n1 /recovery
findmnt --mountpoint /recovery
cd /recovery/CompanyData || exit 1
ls -l
cat employees.txt
sha256sum -c checksums.sha256
```

## Observed recovery result

Transcribed from the recovery terminal with the host address omitted.

```text
documents.txt: OK
employees.txt: OK
finance.txt: OK
project.txt: OK
```

All four files matched the checksum list saved before the snapshot. The list was stored on the same volume, so this checks for accidental changes. An independent copy of the list would strengthen the verification.

## Cleanup

```bash
cd ~
sudo umount /recovery
```

After saving evidence, terminate the two lab instances and remove any remaining lab volumes and the lab snapshot to avoid ongoing costs. Check resource IDs before deletion.

## AWS references

- [Mount an EBS volume on Linux](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-using-volumes.html)
- [Create EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-snapshot.html)
- [Restore a volume from a snapshot](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-restoring-volume.html)
