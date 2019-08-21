Welcome to the lightsail-transferfile wiki!

## 0.Create Lightsail and Enable VPC peering on lightsail.
### VPC peering between Lightsail and Windows EC2 in the same region and AZ.
### Account -> Advanced -> enable VPC peering
## 1.On WindowsPC and Console
### DownLoad file and Share Folder/file
### Set SecuritGroup 135-139 and 445 TCP ingress and set access ip 172.26.xx.xx/20(lighrsail ip)

## 2.On Lightsail and Console
### sudo mount -t cifs -o username=administrator,password=xxxx //172.31.18.109/clusterdata-2011-2 /home/ec2-user/google-data/
### python -m SimpleHTTPServer 8000
### Set SecuritGroup 8000 ingress


