To Install galaxy on a separate volume from OS follow these steps.

1- Create a new empty volume in OpenStack. Volumes->Create Volume
![Screen Shot 2022-02-10 at 5 05 49 PM](https://user-images.githubusercontent.com/14810328/153504543-c2d49454-f813-47ba-acf0-690cf1011a0c.png)

<img width="731" alt="Screen Shot 2022-03-21 at 11 53 46 AM" src="https://user-images.githubusercontent.com/14810328/159299707-d1da3b94-7c91-4c27-9c7f-cf0aacb8637c.png">


2- Attach The created volume to an instance Volums->select your volume->Manage Attachment
![Screen Shot 2022-02-10 at 5 06 31 PM](https://user-images.githubusercontent.com/14810328/153504650-42fb8d87-545c-4daa-a27b-c25d1722a91e.png)


3-ssh to the instance to which new Volume is attached and type `lsblk` to see new volume which is likely /dev/vdb

4- `mkfs -t xfs /dev/vdb` which creates filesystems based on XFS format which is an expandable disk format

5-make a directory where is the mounting point of the new volume. `sudo mkdir /mnt/mountpoint`

6- protect the mountpoint directory. `sudo chattr +i /mnt/mountpoint`

7- Mount the Volume. `sudo mount /dev/vdb /mnt/mountpoint`

8- make the mount automatic after the reboot. 

vi /etc/fstab  add the line. "/dev/vdb /mnt/mountpoint xfs defaults,nofail" 

Make sure the four entries are tab separated.

Change the root directory of galaxy based on the name of the mount directory for example it can be:

`/mnt/mountpoint/srv/galaxy`

References:

1- https://www.cac.cornell.edu/wiki/index.php?title=Volumes#Create

2- https://www.cac.cornell.edu/wiki/index.php?title=Volumes#Attach

3- https://www.cac.cornell.edu/wiki/index.php?title=Red_Cloud_Linux_Instances#Initialize_and_Mount_a_Volume
