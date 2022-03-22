1-Compute->Instances->Launch Instance

<img width="687" alt="Screen Shot 2022-03-21 at 11 32 10 AM" src="https://user-images.githubusercontent.com/14810328/159295399-cfc03759-8a81-49c0-9ea5-39728c459b08.png">

<img width="718" alt="Screen Shot 2022-03-21 at 11 33 08 AM" src="https://user-images.githubusercontent.com/14810328/159295620-bb28c4e0-e443-4e1b-ba08-60d45ad67a57.png">

<img width="732" alt="Screen Shot 2022-03-21 at 11 34 43 AM" src="https://user-images.githubusercontent.com/14810328/159295907-5223ea7b-dba8-4967-94d4-fafe98f700d6.png">

<img width="957" alt="Screen Shot 2022-03-21 at 11 36 08 AM" src="https://user-images.githubusercontent.com/14810328/159296195-a515aa36-68f2-4a9d-84cd-5d701f6f11eb.png">

<img width="956" alt="Screen Shot 2022-03-21 at 11 38 20 AM" src="https://user-images.githubusercontent.com/14810328/159296631-5a3d9369-00cb-449a-b9db-cbe9e411a592.png">

<img width="958" alt="Screen Shot 2022-03-22 at 3 33 34 PM" src="https://user-images.githubusercontent.com/14810328/159561201-f28ed476-99dc-4a2a-a6cd-63e14eb75d77.png">





<img width="382" alt="Screen Shot 2022-03-21 at 11 40 30 AM" src="https://user-images.githubusercontent.com/14810328/159297072-087b80c4-a454-42de-84b9-236bbb151a34.png">

<img width="953" alt="Screen Shot 2022-03-21 at 11 42 15 AM" src="https://user-images.githubusercontent.com/14810328/159297444-138ad4d6-dc60-4ce4-93b8-e73bbb2cd4d4.png">

<img width="959" alt="Screen Shot 2022-03-21 at 11 44 16 AM" src="https://user-images.githubusercontent.com/14810328/159297888-431ce315-f66d-4778-abcd-4391f3d791b2.png">

<img width="955" alt="Screen Shot 2022-03-21 at 11 45 57 AM" src="https://user-images.githubusercontent.com/14810328/159298234-cf795842-13e6-4c76-b7c2-845482e3c455.png">

<img width="955" alt="Screen Shot 2022-03-21 at 11 47 33 AM" src="https://user-images.githubusercontent.com/14810328/159298517-54b0e36c-45b6-4fd1-8d36-bb79904bbaed.png">


2-compute->instances->Associate floating IP.
Associate a floating IP which has a hostname assgined to it already, or associate one of the available floating IPs and then ask form CAC helpdesk for a hostname for the selected floating IP.

3- ssh to that machine with key you already defined when spinned the instance  `ssh -i AliN.pem ubuntu@galaxy.egc.cac.cornell.edu` and then type `lsblk`. Something like this should show up. Make sure the volume is one you asked for.

<img width="618" alt="Screen Shot 2022-03-21 at 12 25 07 PM" src="https://user-images.githubusercontent.com/14810328/159305616-78f82e6d-1adc-4230-8d75-8e921f34df3f.png">









